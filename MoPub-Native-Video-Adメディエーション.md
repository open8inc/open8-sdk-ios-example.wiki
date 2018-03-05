# はじめに
本ドキュメントはOPEN8 Ad Platformの広告をMoPub Native Video Ad経由で配信する方法を解説します。

※本SDKはVersion 1.2.0として公開を予定しています。現在プライベートβ版につき、一時的に低いバージョンが割り当てられます。ご注意下さい。

# 対応環境
iOS 8.0以上に対応しています。

# 必要環境
- Objective-C又はSwiftで開発されたiOS8.0以降対応のアプリ
- Xcode 8以降
- 株式会社オープンエイトより発行されたApp Key

# 導入の流れ
### SDKをインストールします
※プライベートβ版につき、本バージョンはまだCocoapodレポジトリには載っていません。本公開までは以下の方法でインストールをお願いします。  
1. OPEN8.framework.zipをダウンロードします。  
    https://github.com/open8inc/open8-sdk-ios-example/releases/tag/v1.1.1  
1. Podfileを開き、以下のように記載します。    
    `pod 'OPEN8Ad', :path => '＜ダウンロードしたZipファイルへのパス＞'`  
1. インストールします  
    `$ pod install`

### OPEN8 Adを初期化するコードをAppDelegate.mに追加します
Xcodeのプロジェクトを開き、AppDelegate.m ファイルを開きます。 `-(BOOL)application:didFinishLaunchingWithOptions:` で以下サンプルを例にSDKを初期化して下さい。<APP_KEY>には株式会社オープンエイトより発行されたAPP KEYを設定します。
```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // ...
    NSError *error = nil;
    [[OEA sharedInstance] activateWithAppKey:@"<APP_KEY>" option:nil error:&error];
    // ...
}
```
### MoPubとのアダプターファイルを設置します

(OEANativeCustomEvent.h)
```
#import <Foundation/Foundation.h>
#if __has_include(<MoPub/MoPub.h>)
    #import <MoPub/MoPub.h>
#else
    #import "MPNativeCustomEvent.h"
#endif

@interface OEANativeCustomEvent : MPNativeCustomEvent

@end
```

(OEANativeCustomEvent.m)
```
#import "OEANativeCustomEvent.h"

#import "MPNativeAd.h"
#import "MPNativeAdError.h"
#import "MPNativeAdUtils.h"
#import "MPNativeAdConstants.h"
#import "MOPUBNativeVideoAdAdapter.h"
#import "MOPUBNativeVideoAdConfigValues.h"
#import "MPLogging.h"
#import "MPVideoConfig.h"
#import "MPVASTManager.h"
#import "MPNativeAd+Internal.h"

@import OPEN8Ad;

NSString * const kOEAAreaKey = @"area";

@interface OEANativeCustomEvent () <OEAInfeedAdProviderDelegate>

/* 広告取得で必要なオブジェクトをプロパティで保持しています */
@property (nonatomic, strong) id <OEAInfeedAdManagerProtocol> manager;
/* 1 つの AdProvider は 1 つの広告枠に対応しています。広告枠が複数ある場合、ここを配列にします */
@property (nonatomic, strong) id <OEAInfeedAdProviderProtocol> adProvider;

@end


@implementation OEANativeCustomEvent

#pragma mark - MPNativeCustomEvent

- (void)requestAdWithCustomEventInfo:(NSDictionary *)info {
    NSString *area = [info objectForKey:kOEAAreaKey];
    if (!self.manager) {
        self.manager = [[OEA sharedInstance] createAdManager];
    }
    if (!area) {
        self.adProvider = [self.manager createAdProvider];
    } else {
        self.adProvider = [self.manager createAdProviderWithArea:area];
    }
    self.adProvider.delegate = self;
    [self.adProvider fetchAd];
}

#pragma mark - OEAInfeedAdProviderDelegate

- (void)didFetchAdWithAdProvider:(id<OEAInfeedAdProviderProtocol>)adProvider {
    NSString *vastString = adProvider.mopubAd.VASTString;
    if (!vastString) {
        [self.delegate nativeCustomEvent:self didFailToLoadAdWithError:MPNativeAdNSErrorForVASTParsingFailure()];
        return;
    }
    MOPUBNativeVideoAdConfigValues *nativeVideoAdConfigValues = [[MOPUBNativeVideoAdConfigValues alloc]
                                                                 initWithPlayVisiblePercent:adProvider.mopubAd.playVisiblePercent
                                                                 pauseVisiblePercent:adProvider.mopubAd.pauseVisiblePercent
                                                                 impressionMinVisiblePercent:adProvider.mopubAd.impressionMinVisiblePercent
                                                                 impressionMinVisibleSeconds:adProvider.mopubAd.impressionMinVisibleSeconds
                                                                 maxBufferingTime:adProvider.mopubAd.maxBufferingTime
                                                                 trackers:adProvider.mopubAd.trackers];
    if (!nativeVideoAdConfigValues || ![nativeVideoAdConfigValues isValid]) {
        [self.delegate nativeCustomEvent:self
                didFailToLoadAdWithError:MPNativeAdNSErrorForVideoConfigInvalid()];
        return;
    }
    NSDictionary *customInfo = @{
                                 kAdTextKey : adProvider.mopubAd.text ? adProvider.mopubAd.text : @"",
                                 kAdTitleKey : adProvider.mopubAd.title ? adProvider.mopubAd.title : @"",
                                 kAdCTATextKey : adProvider.mopubAd.ctaText ? adProvider.mopubAd.ctaText : @"",
                                 kDefaultActionURLKey : adProvider.mopubAd.defaultActionURLString ? adProvider.mopubAd.defaultActionURLString : @"",
                                 kNativeAdConfigKey : nativeVideoAdConfigValues,
                                 };
    // TODO: customInfoに含められるキーの内、追加で仕様の確認を要する物
    /* kImpressionTrackerURLsKey : adProvider.mopubAd.impressionTrackerURLStrings ? @[adProvider.mopubAd.impressionTrackerURLStrings] : @[], */
    /* kClickTrackerURLKey : adProvider.mopubAd.clickTrackerURLString ? adProvider.mopubAd.clickTrackerURLString : @"", */
    // 以下未対応
    /* kAdIconImageKey : @"https://demo.tremormedia.com/proddev/vast/Blistex1.jpg", */
    /* kAdMainImageKey : @"https://demo.tremormedia.com/proddev/vast/Blistex1.jpg", */
    
    [MPVASTManager fetchVASTWithData:[vastString dataUsingEncoding:NSUTF8StringEncoding]
                          completion: ^(MPVASTResponse *mpVastResponse, NSError *error) {
                              if (error) {
                                  [self.delegate nativeCustomEvent:self
                                          didFailToLoadAdWithError:MPNativeAdNSErrorForVASTParsingFailure()];
                              } else {
                                  [self handleSuccessfulVastParsing:mpVastResponse info:customInfo];
                              }
                          }
     ];
}

- (void)handleSuccessfulVastParsing:(MPVASTResponse *)mpVastResponse info:(NSDictionary *)info
{
    // The MPVideoConfig has only an initializer with VASTResponse. It's passed to the initializer of
    // MOPUBNativeVideoAdapter then added to its `properties`. So must have VAST data.
    NSMutableDictionary *infoMutableCopy = [info mutableCopy];
    [infoMutableCopy setObject:[[MPVideoConfig alloc] initWithVASTResponse:mpVastResponse additionalTrackers:((MOPUBNativeVideoAdConfigValues *)info[kNativeAdConfigKey]).trackers] forKey:kVideoConfigKey];
    MOPUBNativeVideoAdAdapter *adAdapter = [[MOPUBNativeVideoAdAdapter alloc] initWithAdProperties:infoMutableCopy];
    if (adAdapter.properties) {
        MPNativeAd *interfaceAd = [[MPNativeAd alloc] initWithAdAdapter:adAdapter];
        [interfaceAd.impressionTrackerURLs addObjectsFromArray:adAdapter.impressionTrackerURLs];
        [interfaceAd.clickTrackerURLs addObjectsFromArray:adAdapter.clickTrackerURLs];
        // Get the image urls so we can download them prior to returning the ad.
        NSMutableArray *imageURLs = [NSMutableArray array];
        for (NSString *key in [info allKeys]) {
            if ([[key lowercaseString] hasSuffix:@"image"] && [[info objectForKey:key] isKindOfClass:[NSString class]]) {
                if (![MPNativeAdUtils addURLString:[info objectForKey:key] toURLArray:imageURLs]) {
                    [self.delegate nativeCustomEvent:self didFailToLoadAdWithError:MPNativeAdNSErrorForInvalidImageURL()];
                }
            }
        }
        
        [super precacheImagesWithURLs:imageURLs completionBlock:^(NSArray *errors) {
            if (errors) {
                [self.delegate nativeCustomEvent:self didFailToLoadAdWithError:MPNativeAdNSErrorForImageDownloadFailure()];
            } else {
                [self.delegate nativeCustomEvent:self didLoadAd:interfaceAd];
            }
        }];
    } else {
        [self.delegate nativeCustomEvent:self didFailToLoadAdWithError:MPNativeAdNSErrorForInvalidAdServerResponse(nil)];
    }
}

//広告の取得に失敗しました。
- (void)adProvider:(id <OEAInfeedAdProviderProtocol> _Nonnull)adProvider didFailToFetchAdWithError:(NSError * _Nonnull)error {
    [self.delegate nativeCustomEvent:self didFailToLoadAdWithError:error];
}

// 広告の取得はキャンセルされました。WiFiがないことに起因する場合、既に広告が取得済みであることが理由の場合で、
// 広告が取得されたままの状態であれば、その広告を表示します。
- (void)adProvider:(id <OEAInfeedAdProviderProtocol> _Nonnull)adProvider didCancelToFetchAdWithError:(NSError * _Nonnull)error {
    if ([error code] == OEAInfeedAdProviderErrorCodeNoWiFi
        || [error code] == OEAInfeedAdProviderErrorCodeAdAvailable) {
        if (adProvider.ad) {
            [self didFetchAdWithAdProvider:adProvider];
        }
    }
    [self.delegate nativeCustomEvent:self didFailToLoadAdWithError:error];
}

@end
```

### UIViewのサブクラスを作り、広告のレイアウトを調整します。

(OEASampleRendererView.h)
```
#import <UIKit/UIKit.h>
#import "MoPub.h"

// このViewは広告を表示する側がカスタマイズして使用する想定

@interface OEASampleRenderView : UIView <MPNativeAdRendering>

@property (strong, nonatomic) UILabel *titleLabel;
@property (strong, nonatomic) UILabel *mainTextLabel;
@property (strong, nonatomic) UILabel *callToActionLabel;
@property (strong, nonatomic) UIImageView *iconImageView;
@property (strong, nonatomic) UIImageView *mainImageView;
@property (strong, nonatomic) UIImageView *privacyInformationIconImageView;
@property (strong, nonatomic) UIView *videoView;

@end
```

(OEASampleRendererView.m)
```
#import "OEASampleRenderView.h"

@implementation OEASampleRenderView


- (id)initWithFrame:(CGRect)frame {
    self = [super initWithFrame:frame];
    if (self) {
        self.titleLabel = [[UILabel alloc] initWithFrame:CGRectMake(75, 10, 212, 60)];
        [self.titleLabel setFont:[UIFont boldSystemFontOfSize:17.0f]];
        [self.titleLabel setText:@"Title"];
        [self addSubview:self.titleLabel];
        
        self.mainTextLabel = [[UILabel alloc] initWithFrame:CGRectMake(10, 68, 300, 50)];
        [self.mainTextLabel setFont:[UIFont systemFontOfSize:14.0f]];
        [self.mainTextLabel setText:@"Text"];
        [self.mainTextLabel setNumberOfLines:2];
        [self addSubview:self.mainTextLabel];
        
        self.iconImageView = [[UIImageView alloc] initWithFrame:CGRectMake(10, 10, 60, 60)];
        [self addSubview:self.iconImageView];
        
        self.mainImageView = [[UIImageView alloc] initWithFrame:CGRectMake(10, 119, 300, 156)];
        [self.mainImageView setClipsToBounds:YES];
        [self.mainImageView setContentMode:UIViewContentModeScaleAspectFill];
        [self addSubview:self.mainImageView];
        
        self.videoView = [[UIView alloc] initWithFrame:CGRectMake(10, 119, 300, 156)];
        self.videoView.clipsToBounds = YES;
        [self.videoView setContentMode:UIViewContentModeScaleAspectFill];
        [self addSubview:self.videoView];
        
        self.backgroundColor = [UIColor colorWithWhite:0.21 alpha:1.0f];
        self.titleLabel.textColor = [UIColor colorWithWhite:0.86 alpha:1.0f];
        self.mainTextLabel.textColor = [UIColor colorWithWhite:0.86 alpha:1.0f];
        
        self.clipsToBounds = YES;
    }
    return self;
}

- (void)layoutSubviews {
    if (UIInterfaceOrientationIsLandscape(MPInterfaceOrientation())) {
        self.titleLabel.frame = CGRectMake(200, 10, 212, 60);
        self.videoView.frame = CGRectMake(0, 119, 320, 156);
    } else {
        self.titleLabel.frame = CGRectMake(75, 10, 212, 60);
        self.videoView.frame = CGRectMake(10, 119, 300, 156);
    }
}

// The following protocol methods are called when the renderer needs a UI element
// for a specific ad element. Return the view you would like to use for each ad element.
- (UILabel *)nativeMainTextLabel
{
    return self.mainTextLabel;
}

- (UILabel *)nativeTitleTextLabel
{
    return self.titleLabel;
}

- (UILabel *)nativeCallToActionTextLabel
{
    return self.callToActionLabel;
}

- (UIImageView *)nativeIconImageView
{
    return self.iconImageView;
}

- (UIImageView *)nativeMainImageView
{
    return self.mainImageView;
}

- (UIImageView *)nativePrivacyInformationIconImageView
{
    return self.privacyInformationIconImageView;
}

- (UIView *)nativeVideoView
{
    return self.videoView;
}

@end
```

### TableViewへの表示
下記を参考にご導入いただけます。
https://github.com/mopub/mopub-ios-sdk/blob/master/MoPubSampleApp/Controllers/MPNativeAdPlacerTableViewController.m