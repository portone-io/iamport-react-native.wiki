# 라이브러리 활용 예제

간단한 가상의 커머스 앱을 구현하여 본 모듈을 사용하는 방법에 대해 알아보도록 하겠습니다.

## 앱 구성하기

AwesomeMall이라는 가상의 커머스 앱 프로젝트를 구성하겠습니다. 첫 화면에서 제품 정보를 확인한 후, 바로 결제를 할 수 있는 화면으로 이동하여 결제를 진행할 수 있습니다.

본 프로젝트는 다음과 같은 디렉토리 구조를 가질 수 있습니다.

```
- components
- App.js
```

메인 컴포넌트인 App.js에 `<App />` 컴포넌트를 작성합니다.

```
// App.js

import React from 'react';
import { StyleSheet, Text, View } for 'react-native';

export default class App extends React.Component {
  render() {
    return (
      <View>
        <Text>Hello, World!</Text>
      </View>
    );
  }
}
```

## 라우터 설정하기

결제 화면을 추가하기 위해 라우팅 모듈을 사용합니다. 본 예제에서는 [react-navigation](https://reactnavigation.org/) 모듈을 사용하겠습니다.

먼저 react-navigation 모듈을 설치합니다.

```
yarn add react-navigation
```

또는

```
npm install --save react-navigation
```

그 후, 홈 화면을 `<Home />` 컴포넌트에 작성합니다.

```
// components/Home.js

import React from 'react';
import { View, Text, Button } from 'react-native';

class Home extends React.Component {
  render() {
    return (
      <View>
        <Text>AwesomeMall에 오신것을 환영합니다.</Text>
        <Text>Awesome 제품. 9900 원</Text>
        <Button
          title="지금 구매하기"
        />
      </View>
    );
  }
}

export default Home;
```

그 후 `App.js`에서 라우팅 규칙에 `<Home />`을 포함하여 다음과 같이 설정합니다.

```
// App.js

import React from 'react';
import { StyleSheet, Text, View } for 'react-native';
import { createStackNavigator } from 'react-navigation';
import Home from './components/Home';

export default createStackNavigator({
  Home: {
    screen: Home
  }
});
```

이제 본 앱의 기본 화면으로 `<Home />`이 렌더링 됩니다.

## 결제화면 추가하기

그 다음 결제를 위한 결제 화면을 `<Payment />`에 작성합니다.

```
// components/Payment.js

import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import IamportPaymentWebView from 'iamport-react-native';

class Payment extends React.Component {

  handlePaymentSuccess = () => {

  }
  
  handlePaymentFailure = () => {

  }

  render() {
    const parameters = {
      pg: "html5_inicis",
      app_scheme: "myawesomeapp",
      m_redirect_url: "https://myawesomeapp.com/success",
      pay_method: "card",
      merchant_uid: "merchant_" + new Date().getTime(),
      name: "Awesome 제품",
      amount: 9900,
      buyer_email: "customer@gmail.com",
      buyer_name: "김고객",
      buyer_tel: "010-4242-4242",
      buyer_addr: "서울특별시 강남구 영동대로25길",
      buyer_postcode: "06018",
    };

    return (
      <IamportPaymentWebView
        iamportUserCode="imp00000000" // 가맹점 식별 코드
        parameters={parameters}
        onPaymentSuccess={this.handlePaymentSuccess}
        onPaymentFailure={this.handlePaymentFailure}
      />
    );
  }
}

export default Payment;
```

본 컴포넌트는 `iamport-react-native`에서 제공하는 `<IamportPaymentWebView />` 컴포넌트를 렌더링하여 결제 화면을 표시합니다. 해당 컴포넌트에는 가맹점 식별코드를 `iamportUserCode`에 작성하고, 결제 속성들을 객체로 작성하여 `parameters`에 입력합니다. 결제 후 성공 및 실패에 따라 `onPaymentSuccess`, `onPaymentFailure`에 작성된 함수가 실행될 것입니다.

`<Payment />` 컴포넌트를 라우팅 규칙에 추가하겠습니다.

```
// App.js

export default createStackNavigator({
  Home: {
    screen: Home
  },
  Payment: {
    screen: Payment
  }
});
```

## 결제 화면으로 이동하기

`<Payment />`가 라우팅 규칙에 추가되었으니, 사용자에게 결제 화면을 보여주기 위해서는 `<Home />` 컴포넌트에서 `지금 구매하기` 버튼을 누르면 `<Payment />`컴포넌트가 렌더링 되는 로직을 작성해야 합니다.

```
// components/Home.js

handleButtonPress = () => {
  this.props.navigation.navigate('Payment');
}

render() {
  return (
    <View>
      <Text>AwesomeMall에 오신것을 환영합니다.</Text>
      <Text>Awesome 제품. 9900 원</Text>
      <Button
        title="지금 구매하기"
        onPress={this.handleButtonPress}
      />
    </View>
  );
}
```

위와 같이 `<Button />`요소의 `onPress`속성에 `handleButtonPress()`메소드를 입력합니다. `<Button />`이 눌리면 라우팅 규칙에 따라 `<Payment />`가 렌더링 됩니다. 

이와같은 방법으로 결제 화면으로 이동하여, 사용자가 결제를 진행할 수 있도록 할 수 있습니다.