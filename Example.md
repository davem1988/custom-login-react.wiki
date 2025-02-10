# Example usage:

```JSX
import { Login } from 'custom-login-react';

function App() {
  const handleLogin = (e) => { /* your login logic */ };
  const handleRegister = (e) => { /* your registration logic */ };

  return (
    <Login 
      onLogin={handleLogin}
      onRegister={handleRegister}
      bgColor="#f0f0f0"
      btnColor="#007bff"
    />
  );
}
```

[Installation Instructions](Installation)