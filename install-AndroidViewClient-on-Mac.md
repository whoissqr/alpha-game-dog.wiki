### install adb tools
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"\n
brew cask install android-platform-tools\n
adb kill-server ; adb devices\n
```

### install androidviewclient using PIP
```
pip install androidviewclient
pip install Pillow
```

### try the examples to verify installation
```
git clone https://github.com/dtmilano/AndroidViewClient
export ANDROID_VIEW_CLIENT_HOME=/.../.../AndroidViewClient
cd examples
python check-import.py
python dump-simple.py
python screenshot.py 1.png
```