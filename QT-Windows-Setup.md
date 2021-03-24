![QT Logo](http://s3-eu-west-1.amazonaws.com/qt-files/logos/Qt-logo-small.png) &nbsp;
![Windows Logo](https://upload.wikimedia.org/wikipedia/commons/thumb/0/0a/Unofficial_Windows_logo_variant_-_2002%E2%80%932012_%28Multicolored%29.svg/170px-Unofficial_Windows_logo_variant_-_2002%E2%80%932012_%28Multicolored%29.svg.png)
- Download QT Installer from <https://www.qt.io/download-qt-installer>.
- You need to have a Qt Account. You probably need to sign up at this stage. Login with your account.
- At *Installation Folder* stage, choose **Custom installation**.
- Select *only* `Qt/Qt 5.15.0/MSVC 2019 64-bit`. It should download ~1.7 GB.
- Set environment variables. This is the crucial part.
  - **`Qt5_DIR`**: `C:\Qt\5.15.0\msvc2019_64`
  - **`QT_PLUGIN_PATH`**: `%Qt5_DIR%\plugins`
  - **`QT_QPA_PLATFORM_PLUGIN_PATH`**: `%Qt5_DIR%\plugins\platforms`
  - **`QML2_IMPORT_PATH`**: `%Qt5_DIR%\qml`
  - Add `%Qt5_DIR%\bin` to **`PATH`**.
- Install OpenSSL to fix map downloads at runtime.
  - Download [Win64 OpenSSL v1.1.1j MSI](https://slproweb.com/products/Win32OpenSSL.html). (~63 MB)
  - Check **Copy OpenSSL DLLs to: The Windows system directory** checkbox as suggested [here](https://stackoverflow.com/a/58666716/12447766).
- Verify that you can build and run a QT application successfully.
  ```
  mkdir build
  cd build/
  cmake ..
  cmake --build . --config Release
  ./Release/main.exe
  ```
