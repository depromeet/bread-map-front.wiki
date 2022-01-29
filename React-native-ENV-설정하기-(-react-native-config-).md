

# React-native env 설정하기

> react-natvie-config를 사용합니다 :)

우선 [Document](https://github.com/luggit/react-native-config)를 보고 오시는 것을 추천합니다 !

>  React-native 0.60 버전 이상부터는 autolink를 지원하기 때문에 Manual Link 부분은 참고용으로만 보셔도 좋습니다.

## install 

```
yarn add react-native-config
npx pod-install ios
또는
cd ios && pod install
```



## Root Folder

```
// .env.prod
API_KEY=asd

// .env.dev
API_KEY=dsa
```



## Setting Android

````javascript
// ./android/setting.gradle

// android에 react native config 패키지를 적용시킵니다.
include ':react-native-config'
project(':react-native-config').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-config/android')
````



```javascript
//./android/app/build.gradle
apply plugin: "com.android.application"
//환경 구분을 위해 추가해줍니다.
project.ext.envConfigFiles = [
    dev: ".env.dev",
    prod: ".env.prod",
]
//react-native-config를 적용시켜줍니다.
apply from: project(':react-native-config').projectDir.getPath() + "/dotenv.gradle"

// defaultConfig를 찾고 resValue 라인을 추가해줍니다.
defaultConfig {
        applicationId "my.app.id"
        minSdkVersion rootProject.ext.minSdkVersion
        targetSdkVersion rootProject.ext.targetSdkVersion
        versionCode 1
        versionName "1.0"
      + resValue "string", "build_config_package", "my.app.id"
}

// buildTypes를 찾고 matchingFallbacks 라인을 추가해줍니다.
buildTypes {
        debug {
            signingConfig signingConfigs.debug
          + matchingFallbacks = ['debug', 'release']
            ...
        }
        ...
}
        
// flaborDimensions, productFlavors 블럭을 buildTypes이 끝나고 바로 밑에 추가합니다.
flavorDimensions "default"
productFlavors {
	production {}
  development {}
}

```

## Use Android

```
// ./android/app/src/main/AndroidManifest.xml

// "@string/GOOGLE_MAP_API_KEY_ANDROID" 아래와 같은 형태로 config 값을 가져올수 있습니다.
<meta-data
        android:name="com.google.android.geo.API_KEY"
        android:value="@string/CONFIG_KEY" />
```



## Setting IOS

프로젝트를 각 env를 사용하도록 스키마를 분리합니다.
별도로 env를 설정을 분리하지 않을경우는 그냥 넘어가도 됩니다.



Xcode에서 프로젝트를 켜고 Manage Schemes를 선택합니다.

> Edit Scheme를 통해 설정을 하고 Duplicate Schemes를 해서 사용해도 됩니다 :)
> 단 스키마의 명칭은 꼭 구분해주세요

![image-20220129184056518](/Users/hanch/Library/Application Support/typora-user-images/image-20220129184056518.png)



아래와 같이 Schemes를 구분해주고 사용하는 env 구분만큼 추가해줍니다. (ex: ~~development, ~~production, ~~staging)
또한 스키마를 추가하고 오른쪽에 있는 Shared checkbox를 쳌크!

> 스키마를 추가하는 버튼은 Edit버튼 위에 + 버튼입니다. 

![image-20220129184202542](/Users/hanch/Library/Application Support/typora-user-images/image-20220129184202542.png)



이제 추가된 스키마중 하나를 선택하고 `Edit`를 누르시면 아래와 같은 화면이 나타납니다.

![image-20220129184515830](/Users/hanch/Library/Application Support/typora-user-images/image-20220129184515830.png)



오른쪽 사이드 바에  있는 `Build -> Pre-actions`에서 아래와 같이 Script를 추가해줍니다.   

```
cp "${PROJECT_DIR}/../.env.dev" "${PROJECT_DIR}/../.env"
echo ".env.dev" > /tmp/envfile

// .env.dev 에 해당되는 부분은 사용할 env 파일명입니다.
```

스키마의 갯수만큼 위와 같이 스크립트를 반복해서 추가해주시면 됩니다.   
동일한 env를 가지는경우 아래 보이는 `Duplicate Scheme`를 선택하시면 동일한 내용이 자동 복사됩니다.

> 스크립트 추가는 아래 보이는 Duplicate Scheme 위에 + 버튼입니다.



## Use IOS

```
// AppDelegate.m

//상단 import 라인에 추가합니다.
  #import "ReactNativeConfig.h"
  
//사용하는 곳에서는 아래와 같이 사용합니다.
	NSString *mapsApiKey = [ReactNativeConfig envFor:@"CONFIG_KEY"];
  [GMSServices provideAPIKey:mapsApiKey];
```

