## 登壇中に話した方が良さそうなことまとめ


### Aliasに加重設定を加える場合、＄LatestはVersionに指定できない
> [!WARNING]
aliasに加重設定を加える場合、$Latestを指定することはできない。
cdk deployを実行しようとすると、以下のように弾かれてしまう。
> ```shell 
> 4:45:13 PM | UPDATE_FAILED        | AWS::Lambda::Alias              | CdkLambdaVersionAl...ampleAlias6E7DC8B0
> Resource handler returned message: "$LATEST is not supported for an alias pointing to more than 1 version (Service: Lambda, Status Code: 400, Request ID: 4f539cce-ff5c-46d7-ab8c-7e54967245cf)" (RequestToken: a1174c44-58cf-ff1a-3e45-85ca3c460251, HandlerErrorCode: InvalidRequest)
> ```


### Lambda Versionは一つのコードに対して二つ以上発行することはできない
> [!WARNING]
一つのソースコードにlambda versionを二つ同時に
cdk deployを実行しようとすると、以下のように弾かれてしまう。
> ```shell 
> 4:45:13 PM | UPDATE_FAILED        | AWS::Lambda::Alias              | CdkLambdaVersionAl...ampleAlias6E7DC8B0
> Resource handler returned message: "$LATEST is not supported for an alias pointing to more than 1 version (Service: Lambda, Status Code: 400, Request ID: 4f539cce-ff5c-46d7-ab8c-7e54967245cf)" (RequestToken: a1174c44-58cf-ff1a-3e45-85ca3c460251, HandlerErrorCode: InvalidRequest)
> ```

