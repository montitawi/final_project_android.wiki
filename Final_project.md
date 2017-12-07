# BinGo
### Function การทำงาน
* Login เข้าสู่ระบบผ่าน Facebook
* สร้างกระดาน Bingo ได้
* เล่นเกม Bingo ได้
* Share Screen Shot ได้

## Screen Shot
![](https://i.imgur.com/CrfKfrp.png)

## User Interface
* หน้าแรกจะเป็น Icon ของ App และมีปุ่มสำหรับเข้าสู่ระบบด้วย Facebook
* หน้าที่สองจะเป็นหน้าที่ผู้ใช้จะกรอกตัวเลขที่ต้องการเป็นเลขในกระดาน Bingo โดยตัวเลขที่กรอกจะอยู่ในช่วงระหว่าง 1-99
* เมื่อผู้ใช้กรอกเลขที่ไม่ได้อยู่ในช่วงหรือไม่ได้ทำการกรอกเลข ช่องจะเปลี่ยนเป็นสีแดงเพื่อเตือนให้ผู้ใช้ทราบว่ามันผิด
![](https://i.imgur.com/iHfKoED.png)
* หน้าที่สามในเวลาที่ผู้ใช้กรอกเลข จะทำการขึ้น Keyboard แบบ เลขขึ้นมา
* หน้าที่สี่เมื่อผู้ใช้กรอกเสร็จแล้วจะสามารถกดปุ่ม Start เพื่อเริ่มเกม
* หน้าที่ห้าเมื่อผู้ใช้เริ่มเกมไปแล้วถ้าเลขยังไม่ตรงกับเลขที่สุ่ม ก็จะไม่ได้แสดงอะไร
* สามารถดูเลข Bingo และคำอธิบายด้านล่างของตาราง
* หน้าที่หกเมื่อผู้ใช้เล่นจบครบเก้ารอบแล้วเกมจะแสดงผลการเล่น
* ถ้ามีเลขที่ตรงกับเลขในแต่ละช่องของตัวเลขจะเปลี่ยนเป็นสีเขียว
* ในกรณีที่ผู้เล่น Bingo จะมีการแสดงผลดังนี้
![](https://scontent.fbkk18-1.fna.fbcdn.net/v/t31.0-8/24130533_807323022803569_205049694717334326_o.jpg?oh=65bd8188d82c87f2c9c26bc21cc3ae7c&oe=5AD5EA07)
* หน้าที่เจ็ด ถ้าผู้ใช้กดปุ่มแชร์ด้านบน จะเป็นการแชร์ Screen Shot โดยจะมีการถามว่าผู้ใช้ต้องการจะแชร์ไปยังแอพใด
* หน้าที่แปด เป็นตัวอย่างที่ผู้ใช้เลือกจะแชร์ไปยัง Facebook

## API
* Login With Facebook
```
private LoginButton btnLogin;
private CallbackManager callbackManager;
btnLogin.setReadPermissions(Arrays.asList("user_photos", "email", "public_profile"));

        btnLogin.registerCallback(callbackManager, new FacebookCallback<LoginResult>() {
            @Override
            public void onSuccess(LoginResult loginResult) {
                Toast.makeText(MainActivity.this, "Success", Toast.LENGTH_SHORT).show();
                goBingoGame();

            }

            @Override
            public void onCancel() {
                Toast.makeText(MainActivity.this, "Cancel Login ", Toast.LENGTH_SHORT).show();

            }

            @Override
            public void onError(FacebookException e) {
                Toast.makeText(MainActivity.this, "Error " + e, Toast.LENGTH_SHORT).show();
            }
        });
    }
@Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        callbackManager.onActivityResult(requestCode, resultCode, data);

    }
```

## APK
[File APK](https://drive.google.com/file/d/14P14cjlvTyXjiCFLOUKtEsPSEMbLZXh6/view?usp=sharing)

## Presentation Video
[Presentation Video](https://youtu.be/JtLlTer5JJs)

## PlayStore
[Play Store](https://play.google.com/store/apps/details?id=kmitl.finalproject.montita58070114.bingo)