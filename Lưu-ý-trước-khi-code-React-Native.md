Cấu hình biến môi trường ANDROID_HOME bằng cách lấy địa chỉ của sdk và dán vào Environment variables.

Vào powershell chạy lệnh:

```bash
setx PATH "$env:PATH;Địa chỉ đến platform-tools;"
```

Chạy dự án:
```bash
npx react-native run-android
```
