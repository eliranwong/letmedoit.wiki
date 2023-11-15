# Plugins - Install Additional Packages

You can install additional packages to add more functionalities to myHand AI

For example, in plugin "[simplified Chinese to traditional Chinese](https://github.com/eliranwong/myHand.ai/blob/main/plugins/simplified%20Chinese%20to%20traditional%20Chinese.py)", package "opencc" is installed when import is failed.

```
try:
    from opencc import OpenCC
except:
    from utils.install import *
    installmodule(f"--upgrade opencc")
```

# More about myHand AI Plugins

https://github.com/eliranwong/myHand.ai/wiki/_new#more-about-myhand-ai-plugins

https://github.com/eliranwong/myHand.ai/wiki/Plugins-%E2%80%90-Overview