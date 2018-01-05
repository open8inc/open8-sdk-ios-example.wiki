# はじめに

本ドキュメントではOPEN8 Ad Platform SDKを導入し広告を表示するまでの手順をご説明します。

# 対応環境
iOS 8.0 以降に対応しています。  

# 必要環境
- Objective-C又はSwiftで開発されたiOS8.0以降対応のアプリ
- Xcode 8以降
- 株式会社オープンエイトより発行されたApp Key

# 導入の流れ
## CocoaPods での導入の流れ
1. SDKをインストールします。
2. フィードに広告を設定します。
3. ATSの設定をします。

## ダウンロードして導入の流れ（準備中）
1. SDKをダウンロードします。
2. XcodeにSDK、必要なframeworkを追加します。
3. フィードに広告を設定します。
4. ATSの設定をします。

# CocoaPodsでの導入の流れ
## SDKのインストール
CocoaPodsを利用した導入方法 をご説明します。Podfileに以下の行を追加して下さい。

```
pod 'OPEN8Ad'
```

OPEN8 Ad SDKをインストールします。
```
pod install
```

## フィードへ広告を設定

#### キーの設定
Xcodeのプロジェクトを開き、`AppDelegate.m` ファイルを開きます。
`-(BOOL)application:didFinishLaunchingWithOptions:`で以下サンプルを例にSDKを初期化して下さい。`<APP_KEY>`には株式会社オープンエイトより発行されたAPP KEYを設定します。

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // ...
    NSError *error = nil;
    [[OEA sharedInstance] activateWithAppKey:@"<APP_KEY>" option:nil error:&error];
    // ...
}
```
第2引数の `option` については、[設定可能なオプション](https://github.com/open8inc/open8-sdk-ios-example/wiki/OPEN8-Ad-Platform-SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89#%E8%A8%AD%E5%AE%9A%E5%8F%AF%E8%83%BD%E3%81%AA%E3%82%AA%E3%83%97%E3%82%B7%E3%83%A7%E3%83%B3)をご参照ください。

次に広告を取得し表示します。以下例では、`UITableViewController`を継承した`YourTableViewController`クラスで広告を取得しています。  
特に指定のない限り`UICollectionViewController`においても同様の手続きで実装が可能です。

#### 広告取得用インスタンスの準備

```objc
@import OPEN8Ad;

@interface YourTableViewController ()

// 広告取得で必要なオブジェクトをプロパティで保持しています。
@property (nonatomic, strong) id <OEAInfeedAdManagerProtocol> manager;
// 1 つの AdProvider は 1 つの広告枠に対応しています。
// 広告枠が複数ある場合、ここを配列にして複数の AdProvider インスタンスを持ちます。
@property (nonatomic, strong) id <OEAInfeedAdProviderProtocol> adProvider;

@end

@implementation YourTableViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // 広告取得用のオブジェクトを生成します。
    self.manager = [[OEA sharedInstance] createAdManager];
    self.adProvider = [self.manager createAdProvider];
    // OPEN8よりエリアの指定があった場合は、上のcreateAdProviderに変わり
    // 以下のcreateAdProviderWithを利用して設定して下さい。 
    // self.adProvider = [self.manager createAdProviderWithArea:@"指定されたエリア名"];
}
```

- 広告の取得は、実際に広告が表示される画面より前の画面で行うことができます。その場合、広告の画面が表示された時に、素早く広告を表示できます。

#### セルの登録

この例では広告を表示する`UITableView`に`OEAInfeedAdTableViewCell`クラスを予め登録します。登録は適宜必要に応じて行って下さい。  
`UICollectionView`をご利用の場合、`OEAInfeedAdCollectionViewCell`をご登録下さい。  
```objc
// CellReuseIdentifer文字列を定義しています。
static NSString * const kAdCellIdentifier = @"AdCellIdentifier";

- (void)viewDidLoad {
    [super viewDidLoad];
    // ...
    // セルを登録します。
    [self.tableView registerClass:[OEAInfeedAdTableViewCell class]
           forCellReuseIdentifier:kAdCellIdentifier];
}
```

#### セルインスタンスの生成(UITableView)

`UITableView`で広告を表示する場合、`OEAInfeedAdTableViweCell`が`UITableViewCell`を継承した広告表示用のクラスとなります。 `-(UITableViewCell *)tableView:cellForRowAtIndexPath:`で生成し返して下さい。  

```objc
- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    UITableViewCell *cell;
    // 現在のindexPathにおいて広告を表示すべきか判定を行います。
    // この例では-(BOOL)isAdCellAtIndexPath:メソッドで判定できるものとします。
    if ([self isAdCellAtIndexPath:indexPath]) {
        // 広告の表示処理を行うため、登録されている広告セルを取得します。
        cell = [tableView dequeueReusableCellWithIdentifier:kAdCellIdentifier
                                               forIndexPath:indexPath];
        // 広告が準備できているため、表示設定をします。
        [self.manager bindAdProvider:self.adProvider
                              toCell:(OEAInfeedAdTableViewCell *)cell
                         onTableView:self.tableView];
        // 広告がない場合、セルを非表示にします。
        cell.hidden = (self.adProvider.ad == nil);
    }
    else {
        // 広告以外のセルの処理を行って下さい。
        cell = [tableView dequeueReusableCellWithIdentifier:@"CellIdentifier"
                                               forIndexPath:indexPath];
        // ...
    }
    return cell;
}
```

#### セルインスタンスの生成(UICollectionView)

`UICollectionView`で広告を表示する場合、`OEAInfeedAdCollectionViewCell`が`UICollectionViewCell`を継承した広告表示用のクラスとなります。`-(UICollectionViewCell *)collectionView:cellForItemAtIndexPath:`で生成し返して下さい。  

```objc
- (UICollectionViewCell *)collectionView:(UICollectionView *)collectionView cellForItemAtIndexPath:(NSIndexPath *)indexPath {
    UICollectionViewCell *cell;
    // 現在のindexPathにおいて広告を表示すべきか判定を行います。
    // この例では-(BOOL)isAdCellAtIndexPath:メソッドで判定できるものとします。
    if ([self isAdCellAtIndexPath:indexPath]) {
        // 広告の表示処理を行うため、登録されている広告セルを取得します。
        cell = [collectionView dequeueReusableCellWithReuseIdentifier:kAdCellIdentifier
                                                         forIndexPath:indexPath];
        // 広告が準備できているため、表示設定をします。
        [self.manager bindAdProvider:self.adProvider
                              toCell:(OEAInfeedAdCollectionViewCell *)cell
                    onCollectionView:self.collectionView];
        // 広告がない場合、セルを非表示にします。
        cell.hidden = (self.adProvider.ad == nil);
    }
    else {
        // 広告以外のセルの処理を行って下さい。
        cell = [collectionView dequeueReusableCellWithReuseIdentifier:@"CellIdentifier"
                                                         forIndexPath:indexPath];
        // ...
    }
    return cell;
}
```
#### 広告表示のための再描画

広告の取得にはサーバーとの通信が発生します。そのため、`- (UITableViewCell *)tableView:cellForRowAtIndexPath:`又は`- (UICollectionViewCell *)collectionView:cellForItemAtIndexPath:`が呼び出された後に広告の準備が整うことがあります。
広告取得の通知を`OEAInfeedAdProviderDelegate` プロトコルから受け取り、広告取得後に`UITableView`もしくは`UICollectionView`をリロードして下さい。

```objc
@interface YourTableViewController () <OEAInfeedAdProviderDelegate>

@end

- (void)viewDidLoad {
    // ...
    self.adProvider = [self.manager createAdProvider];
    // 広告取得通知は各 adProvider から送られます。
    self.adProvider.delegate = self;
    // ...
}

- (void)didFetchAdWithAdProvider:(id<OEAInfeedAdProviderProtocol>)adProvider {
    [self.tableView reloadData];
}
```

#### セルの高さ指定(UITableView)

`tableView:heightForRowAtIndexPath:`での広告セルの高さ指定には、`adProvider.height`をご利用下さい。また、`tableView:estimatedHeightForRowAtIndexPath:`を指定する場合、同様に`adProvider.estimatedHeight`がご利用いただけます。これらは表示する広告がない状態では0を返します。

```objc
- (CGFloat)tableView:(UITableView *)tableView heightForRowAtIndexPath:(NSIndexPath *)indexPath {
    // 現在のindexPathにおいて広告を表示すべきか判定を行います。
    // この例では-(BOOL)isAdCellAtIndexPath:メソッドで判定できるものとします。
    if ([self isAdCellAtIndexPath:indexPath]) {
        return self.adProvider.height;
    } else {
        // 広告以外のセルの高さを返します
        ...
    }
}

- (CGFloat)tableView:(UITableView *)tableView estimatedHeightForRowAtIndexPath:(NSIndexPath *)indexPath {
    // 現在のindexPathにおいて広告を表示すべきか判定を行います。
    // この例では-(BOOL)isAdCellAtIndexPath:メソッドで判定できるものとします。
    if ([self isAdCellAtIndexPath:indexPath]) {
        return self.adProvider.estimatedHeight;
    } else {
        // 広告以外のセルの高さを返します。
        ...
    }
}
```

## 設定可能なオプション

### アプリ内ブラウザ（WebView）
アプリ内ブラウザ（WebView）を使用し 、ユーザーがブラウザを開くリンクをタップした時に、OSのデフォルトとして設定されたブラウザ（Safari）にアプリを切り替えずに、アプリ内でウェブページを表示することが可能です。この設定を有効にするには、OEAOptionEnableInAppWebViewKey キーに対して @YES を設定して下さい。
  
※ デフォルト値は @NO で、 Safari が立ち上がります。  
※ iOS9 で実装された `SFSafariViewController` を利用しています。 iOS8 系では、通常と同じように Safari が立ち上がります。  

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // ...
    NSError *error = nil;
    NSDictionary *option = @{OEAOptionEnableInAppWebViewKey : @YES};
    [[OEA sharedInstance] activateWithAppKey:@"<APP_KEY>" option:option error:&error];
    // ...
}
```

### WiFi接続時のみデータダウンロード
WiFi 接続時のみ広告を読み込むことで、データ量を抑える事ができます。  
この設定を有効にするには、 `OEAOptionFetchAdOnWiFiOnlyKey` キーに対して `@YES` を設定して下さい。  
※ デフォルト値は @NO で、 4G/3G 環境でも広告を読み込みます。  
※ 広告データを読み込めていない場合は、広告は表示されません。

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // ...
    NSError *error = nil;
    NSDictionary *option = @{OEAOptionFetchAdOnWiFiOnlyKey : @YES};
    [[OEA sharedInstance] activateWithAppKey:@"<APP_KEY>" option:option error:&error];
    // ...
}
```

### 文字色・文字サイズの変更
文字の色、文字サイズは以下の設定により変更が可能です。可読性の低い文字色、フォントにご注意下さい。広告枠全体の背景色の設定は通常通りcell.backgroundColorより行って下さい。

```objc
- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    // ...
    // cellはOEAInfeedAdTableViewCellのインスタンスです。
    cell.titleColor = [UIColor ...];
    cell.titleFont = [UIFont ...];
    cell.descriptionColor = [UIColor ...];
    cell.descriptionFont = [UIFont ...];
    cell.lpButtonColor = [UIColor ...];
    cell.lpButonFont = [UIFont ...];
    // ...
}
```

## 注意事項
- 本広告の高さは表示される広告により都度変わります。そのためOEAInfeedAdCollectionViewCellを利用する場合、iOS 8.0, 9.0では高さの設定方法次第で正しく表示されないケースがございますのでご注意下さい。
