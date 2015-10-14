```sh
yo iac --appName='App Name' # set appName via CLI
yo iac --skip-welcome-message # skips welcome message
yo iac --skip-sdk # skip adding cordova platforms and plugins (sdk-specific) for travis
yo iac --skip-install # for debugging purposes, no npm and bower install
yo iac --skip-prompts # for debugging purposes, run with predefined answers
yo iac --ios-only # in conjunction with --skip-prompts
yo iac --android-only # in conjunction with --skip-prompts
yo iac --no-cordova # in conjunction with --skip-prompts, no platforms/plugins
```