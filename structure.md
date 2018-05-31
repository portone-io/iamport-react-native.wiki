# 모듈 설계 구조

아임포트 결제 서비스를 사용하여 모바일 앱에서 결제를 진행하기 위해 웹뷰(`<WebView />`)를 활용합니다. 웹뷰에서 결제 웹페이지를 표시하고, 사용자가 결제를 완료하면 결제 결과를 `window.postMessage()` 메소드를 활용하여 컴포넌트 밖으로 데이터를 전달하고, 그 결과에 따른 로직을 작성할 수 있습니다.

## 웹뷰에 html 삽입

웹뷰에서 표시할 html코드를 삽입했습니다. 웹뷰의 `source` 속성에 `{ html: this.getHtmlSource() }` 객체를 작성했습니다.

여기서 `getHtmlSource()`는 html 코드를 생성하는 메소드입니다. 컴포넌트로 전달된 `iamportUserCode`와 결제에 필요한 여러 속성들을 html 내부의 `<script />` 태그에 동적으로 작성합니다. 아임포트 javascript 모듈을 부르고 `IMP.init()`과 `IMP.request_pay()`를 호출하게 됩니다.

```
getHtmlSource = () => {
    const html = `
        <!DOCTYPE html>
        <html>
            <head>
                <script type="text/javascript" src="http://code.jquery.com/jquery-latest.min.js" ></script>
                <script type="text/javascript" src="https://service.iamport.kr/js/iamport.payment-1.1.5.js"></script>
                <script type="text/javascript">
                    ${this.getIMPInitScript()}
                </script>
                <style>
                    .message {
                        text-align: center;
                        height: 100vh;
                    }
                    .message-text {
                        line-height: 100vh;
                    }
                </style>
            </head>
            <body>
                <div class="message">
                    <span class="message-text">잠시만 기다려주세요.</span>
                </div>
                <script type="text/javascript">
                    ${this.getIMPRequestPayScript()}
                </script>
            </body>
        </html>
    `;
    return html;
}
```

```
getIMPInitScript = () => {
    const { iamportUserCode } = this.props;
    const script = `
        var IMP = window.IMP;
        IMP.init("${iamportUserCode}");
    `;

    return script;
}
```

```
getIMPRequestPayScript = () => {
    const { pg } = this.props.parameters;
    const isCallbackSupported = CALLBACK_SUPPORT_PG_LIST.includes(pg);

    const script = `
        var params = ${JSON.stringify(this.props.parameters)};
        function requestPay() {
            IMP.request_pay(params${isCallbackSupported ? `, function(rsp) {
                window.postMessage(JSON.stringify(rsp));
            }` : ""});
        }
        requestPay();
    `;

    return script;
}
```

## 결제 결과 판단하기

`getIMPRequestPayScript` 메소드에는 결제 프로세스가 종료되면, 프로세스 결과를 담은 객체를 `window.postMessage()` 메소드를 통해 컴포넌트 바깥에 전달하는 로직이 작성되어 있습니다. `<WebView/>`는 `onMessage` props를 호출하게 되며, 해당 props에 작성된 `handlePostMessage()` 메소드가 호출됩니다.

```
handlePostMessage = (e) => {
    const { onPaymentSuccess, onPaymentFailure } = this.props;
    const data = JSON.parse(e.nativeEvent.data);

    if (data.success) {
        onPaymentSuccess(data);
    } else {
        onPaymentFailure(data);
    }
}
```

`handlePostMessage`는 웹뷰가 전달한 이벤트 객체에서 `data`를 추출한 뒤 `data.success`의 값으로 결제 프로세스의 성공 유무를 판단하게 됩니다. 성공시에는 `onPaymentSuccess()`를 호출하고 실패시에는 `onPaymentFailure()`를 호출합니다. 

## appscheme 처리하기

`<WebView />`의 `onNavigationStateChange`에 작성된 `handleNavigationStateChange`는 웹뷰의 url이 변경될 때마다 url scheme을 확인하고 컴포넌트의 state에 저장하게 됩니다.

```
handleNavigationStateChange = (state) => {
    const { url } = state;

    ... 중략 ...

    const scheme = url.split("://")[0];
    if (scheme !== "http" && scheme !== "https" && scheme !== "about:blank") {
        this.setState({ targetScheme: scheme });
    }
}
```

appscheme에 일치하는 앱이 디바이스에 설치되어 있다면 해당 앱으로 이동합니다. 하지만 일치하지 않는 앱이 존재할 경우 해당 앱을 다운로드 받을 수 있도록 앱스토어 페이지로 이동시킵니다. 해당 로직의 처리는 `handleWebViewError`에 작성되어 있습니다.

```
handleWebViewError = () => {
    const { targetScheme } = this.state;
    if (targetScheme) {
        Linking.openURL(MARKET_URL_IOS[targetScheme]);
    }
    this.handleJSInWebView(`
        window.stop();
        window.history.back();
    `);
}
```

본 메소드에서는 `Linking.openURL()`를 호출하여 appScheme에 대응하는 앱스토어 페이지로 이동시킵니다.