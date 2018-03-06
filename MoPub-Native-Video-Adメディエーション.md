# はじめに
本ドキュメントはOPEN8 Ad Platformの広告をMoPub Native Video Ad Mediation経由で配信する方法を解説します。

※本SDKはVersion 1.2.0として公開を予定しています。現在プライベートβ版につき、一時的に低いバージョンが割り当てられます。ご注意下さい。

# 対応環境
iOS 8.0以上に対応しています。

# 必要環境
- Objective-C又はSwiftで開発されたiOS8.0以降対応のアプリ
- Xcode 8以降
- 株式会社オープンエイトより発行されたApp Key
- [mopub-ios-sdk 4.19.0](https://github.com/mopub/mopub-ios-sdk/tree/4.19.0)

# 導入の流れ
## mopub-ios-sdkをインストールします
[mopub-ios-sdkのページ](https://github.com/mopub/mopub-ios-sdk/tree/4.19.0)を参考にインストールして下さい。

## SDKをインストール
※プライベートβ版につき、本バージョンはまだCocoapodレポジトリには載っていません。本公開までは以下の方法でインストールをお願いします。  
1. OPEN8.framework.zipをダウンロードします。  
    https://github.com/open8inc/open8-sdk-ios-example/releases/tag/v1.1.4  
1. Podfileを開き、以下のように記載します。    
    `pod 'OPEN8Ad', :path => '＜ダウンロードしたZipファイルへのパス＞'`  
1. インストールします  
    `$ pod install`

## OPEN8 Adの初期化
Xcodeのプロジェクトを開き、AppDelegate.m ファイルを開きます。 `-(BOOL)application:didFinishLaunchingWithOptions:` で以下サンプルを例にSDKを初期化して下さい。<APP_KEY>には株式会社オープンエイトより発行されたAPP KEYを設定します。
```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // ...
    NSError *error = nil;
    [[OEA sharedInstance] activateWithAppKey:@"<APP_KEY>" option:nil error:&error];
    // ...
}
```
## MoPubとのアダプターファイルを設置

[こちらのURL](https://github.com/open8inc/open8-sdk-ios-example/releases/tag/v1.1.4)からOEANativeCustomEvent, OEASampleRendererViewクラスをXCodeのプロジェクトに組み込んで下さい。  

## TableViewへの表示
下記MoPub SDKの[サンプルクラス](https://github.com/mopub/mopub-ios-sdk/blob/master/MoPubSampleApp/Controllers/MPNativeAdPlacerTableViewController.m)を参考にTableView等にNative Video Adをご導入下さい。  
  
(参考：`MPTableViewAdPlacer`のセットアップ方法)
```objc
#pragma mark - AdPlacer

- (void)setupAdPlacer {
    MPNativeAdRequestTargeting *targeting = [MPNativeAdRequestTargeting targeting];
    
    MOPUBNativeVideoAdRendererSettings *nativeVideoAdSettings = [[MOPUBNativeVideoAdRendererSettings alloc] init];
    nativeVideoAdSettings.renderingViewClass = [<#OEASampleRenderView#> class];
    nativeVideoAdSettings.viewSizeHandler = ^(CGFloat maximumWidth) {
        return CGSizeMake(<#Width#>, <#Height#>);
    };
    
    NSMutableArray * configurations = [[NSMutableArray alloc] init];
    
    MPNativeAdRendererConfiguration *nativeVideoConfig = [MOPUBNativeVideoAdRenderer rendererConfigurationWithRendererSettings:nativeVideoAdSettings];
    nativeVideoConfig.supportedCustomEvents = @[@"OEANativeCustomEvent"];
    [configurations addObject:nativeVideoConfig];
    
    self.placer = [MPTableViewAdPlacer placerWithTableView:self.tableView viewController:self rendererConfigurations:@[nativeVideoConfig]];
    self.placer.delegate = self;
    [self.placer loadAdsForAdUnitID:<#MoPub API Key#> targeting:targeting];
}
```