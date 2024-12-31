### Problem

```dart
 NaverLoginButton(
    onPressed: () {
      NaverLoginSDK.authenticate(callback: OAuthLoginCallback(
        onSuccess: () {
          Log.d("onSuccess..");
          // final token = await NaverLoginSDK.getAccessToken();
          // Log.i('token:$token');
          NaverLoginSDK.profile(callback: ProfileCallback(
            onSuccess: (resultCode, message, response) {
              final userProfile = NaverLoginProfile.fromJson(response: response);
              Log.i('userProfile:$userProfile');
            },
          ));
        },
    ...
    ..
```

If you execute it as described above, you will see an error log. <br/>
This is a bug caused by the cross-application of functions, and it can be resolved by adding a slight delay. <br/><br/>

### Solved

```dart
NaverLoginButton(
    onPressed: () {
      NaverLoginSDK.authenticate(callback: OAuthLoginCallback(
        onSuccess: () {
          Log.d("onSuccess..");
          // final token = await NaverLoginSDK.getAccessToken();
          // Log.i('token:$token');
          <<<<<<<<< /* Adding a slight delay */
          Future.delayed(Duration.zero, () {
          >>>>>>>>>
            NaverLoginSDK.profile(callback: ProfileCallback(
              onSuccess: (resultCode, message, response) {
                final userProfile = NaverLoginProfile.fromJson(response: response);
                Log.i('userProfile:$userProfile');
              },
            ));
          });
        },
    ...
    ..
```