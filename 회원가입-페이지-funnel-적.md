회원가입 페이지는 2단계로 나뉘어져 있습니다.

1. 로그인을 위한 이메일, 비밀번호 입력 단계
2. 프로필을 위한 이미지, 사용자 이름, 계정 ID, 소개 입력 단계

1단계에서 2단계로 넘어갈 때 useNavigate를 사용했고, 이메일과 비밀번호는 state 옵션으로 넘겨주었습니다.

```js
// src\features\auth\components\AuthForm.jsx
navigate('/signup/profile', { state: { email, password } });
```

```jsx
// src\features\auth\routes\SignupProfilePage.jsx
export default function SignupProfilePage() {
  const navigate = useNavigate();
  const { state } = useLocation();
  const { signup } = useAuth();
  const [emailAndPassword, setEmailAndPassword] = useState(null);

  useEffect(() => {
    if (state) {
      setEmailAndPassword(state);
    } else {
      navigate('/signup');
    }
  }, [state]);

  return (
    <ProfileInfoForm
      onSubmit={signup}
      buttonText="내 작품을 세상에 소개하러 가기"
      initData={emailAndPassword}
    />
  );
}

// src\features\auth\components\ProfileInfoForm.jsx
const handleSubmit = (e) => {
  e.preventDefault();
  const userData = {
    email: initData?.email,
    password: initData?.password,
    image: image || DEFAULT_PROFILE_IMG_URL,
    username,
    accountname,
    intro,
  };
  onSubmit(userData);
};
```

이렇게 구현해도 정상적으로 작동하나 관리가 복잡했습니다.

전역상태로 변경도 고려해봤지만 단 2개의 컴포넌트에서만 필요한 정보를 전역 상태로 만드는 것을 비효율적이라는 생각이 들었고,
[SLASH 23 - 퍼널: 쏟아지는 페이지 한 방에 관리하기](https://toss.im/slash-23/session-detail/A1-3)에서 본 퍼널을 적용해보았습니다.

```jsx
// src\features\auth\routes\SignupPage.jsx
export default function SignupPage() {
  const [signupData, setSignupData] = useState();
  const [step, setStep] = useState('로그인정보');

  const { signup } = useAuth();

  const goToProfileInfo = (signinData) => {
    setSignupData(signinData);
    setStep('프로필정보');
  };

  const handleSignup = (profileData) => {
    signup({ ...signupData, ...profileData });
  };

  return (
    <>
      {step === '로그인정보' && (
        <AuthForm
          onSubmit={goToProfileInfo}
          buttonText="다음"
          isCheckValid="ture"
        />
      )}
      {step === '프로필정보' && (
        <ProfileInfoForm
          onSubmit={handleSignup}
          buttonText="내 작품을 세상에 소개하러 가기"
        />
      )}
    </>
  );
}
```

퍼널을 적용하니 회원가입 api 호출에 필요한 상태를 페이지에서 지역상태로 관리하면서 흐름을 쉽게 추적할 수 있었습니다.
