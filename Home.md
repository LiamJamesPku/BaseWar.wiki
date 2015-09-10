Welcome to the BaseWar wiki!

因为是cocos2dx 2.x版本，目前是用的是32位编译，不支持上线。

ccsprite的子类，同时继承cctouchDelegate后，需要重新初始化方法，不能依然使用ccsprite基类的初始化方法，不然会导致新建的是一个ccsprite基类的对象，导致没有继承cctouchDelegate