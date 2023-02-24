import {AppRegistry, LogBox} from 'react-native';
import App from './App';
import {name as appName} from './app.json';

AppRegistry.registerComponent(appName, () => App);
==========================================================
所有新创建的rn项目,初始入口都是app.js文件.

如果要修改入口文件, 只需要修改index.js即可

===================================================

知识点: AppRegistry是js运行所有React Native应用的入口. 

应用程序根组件需要通过AppRegistry.registerComponent()注册之后,原生系统才可以加载应用的bundle包并且触发AppRegistry.runApplication来运行应用.


