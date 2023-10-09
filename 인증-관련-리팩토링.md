## 인증 로직 리팩토링

이전에는 로그인 시 응답으로 받은 데이터를 recoil을 사용해 전역으로 관리했고 recoil-persist 라이브러리를 사용해 로컬스토리지에 저장했습니다.

서버상태 분리를 위해 리액트 쿼리를 도입했을 때, 인증 데이터도 서버상태라고 생각했습니다.
그래서 서버상태는 리액트 쿼리로 관리하는게 적절하다고 판단해 적용했습니다.

쿼리 클라이언트 캐시에 staleTime 1시간으로 저장했습니다.
시간을 길게 정한 이유는 해당 유저 데이터는 로그인 이후 직접 프로필을 수정하지 않는 한 변하지 않는 데이터이기 때문에 길게 설정했습니다.

```jsx
// src\hooks\useAuth.js
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { useNavigate } from 'react-router-dom';

import { useToast } from './useModal';

import { getMyInfo } from '@/features/auth/api/getMyInfo';
import { signinWithData } from '@/features/auth/api/signin';
import { signupWithData } from '@/features/auth/api/signup';
import userStorage from '@/util/userStorage';

export const USER_KEY = 'user';

const useAuth = () => {
  const queryClient = useQueryClient();
  const navigate = useNavigate();
  const { openToast } = useToast();
  const ONE_HOUR = 1000 * 60 * 60;

  const setUserQueryData = (user) => {
    queryClient.setQueryData([USER_KEY], user);
  };

  const { mutate: signin } = useMutation({
    mutationFn: (signinData) => signinWithData(signinData),
    onSuccess: (res) => {
      // 에러 시 http 상태코드는 200, 응답으로 status와 message 반환
      if (res.status === 422) {
        throw new Error(res.message);
      }
      userStorage.setUser(res.user);
      setUserQueryData(res.user);
    },
    onError: (error) => openToast({ message: error.message, status: 'error' }),
  });

  const { mutate: signup } = useMutation({
    mutationFn: (signupData) => signupWithData(signupData),
    onSuccess: () => {
      navigate('/signin');
      openToast({ message: '회원가입에 성공하였습니다!' });
    },
    onError: (error) => {
      openToast({ message: error.response.data.message, status: 'error' });
    },
  });

  const signout = () => {
    userStorage.removeUser();
    queryClient.removeQueries([USER_KEY]);
  };

  const { data: user } = useQuery({
    queryKey: [USER_KEY],
    queryFn: getMyInfo,
    staleTime: ONE_HOUR,
    initialData: userStorage.getUser(),
  });

  return { signin, signup, signout, user };
};

export default useAuth;
```

```jsx
// src\util\userStorage.js
const USER_KEY = 'user';

const userStorage = {
  setUser: (user) => localStorage.setItem(USER_KEY, JSON.stringify(user)),
  getUser: () => JSON.parse(localStorage.getItem(USER_KEY)),
  removeUser: () => localStorage.removeItem(USER_KEY),
};

export default userStorage;
```

## Private, Public 라우터

기존 PrivateRouter 추가로 로그인이 되지 않은 상태라면 해당 페이지 접속 시 로그인 페이지로 리다이렉트 처리 하였습니다.

하지만 그 뿐만 아니라 로그인이 되어있는 상태에서도 로그인 페이지에 접속은 불필요하다고 생각했습니다.

따라서 인증 상태에 관계 없이 접속 가능한 `commonRoutes`, 인증되지 않은 상태에서만 접속 가능한 `publicRoutes`, 인증 상태에서만 접속 가능한 `privateRoutes` 총 3가지로 나눴습니다.

```jsx
export default function Router() {
  const { user } = useAuth();

  const commonRoutes = [
    ...
  ];

  const element = useRoutes([
    ...commonRoutes,
    { element: <PublicRoute user={user} />, children: publicRoutes },
    { element: <PrivateRoute user={user} />, children: privateRoutes },
  ]);

  return element;
}
```

라우터에서는 유저 데이터를 쿼리해서 인증된 상태라면 로그인, 회원가입 경로에 접속시 홈페이지로 내비게이트하고, 인증되지 않은 상태라면 프라이빗 라우트에 접속 시 로그인 페이지로 내비게이트되게 했습니다.
