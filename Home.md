# CHaserConnector リファレンスマニュアル
[サンプル](https://github.com/s1v/CHaser_Connector/tree/master/CHaser_Connector_Sample)もあります。

## Connector
### Properties
- `CurrentTurn`: 現在のターン。GetReady + (AnyAction)で1ターンとしてカウントします。

### Constructor
> arguments:  
> `string ip` 接続先IPアドレス  
> `int port` 接続先ポート番号  
> `string name` 表示名  
> `bool doLogging = true` ログ出力可否

### Connect()
コンストラクターに渡された値を元にCHaserサーバーとの接続を確立し、表示名を送信します。

### Dispose()
CHaserサーバーから切断しConnectorを破棄します。

***

### Connector.GetReady()
> return: `(FieldObject)int[]` 周囲9マスの情報

周囲の情報を取得します。必ずターンのはじめに実⾏する必要があります。

## Connector.Walk~
### Connector.WalkUp()
> return: `(FieldObject)int[]` 移動先周囲9マスの情報

上に移動します。

### Connector.WalkDown()
> return: `(FieldObject)int[]` 移動先周囲9マスの情報

下に移動します。

### Connector.WalkLeft()
> return: `(FieldObject)int[]` 移動先周囲9マスの情報

左に移動します。

### Connector.WalkRight()
> return: `(FieldObject)int[]` 移動先周囲9マスの情報

右に移動します。

## Connector.Look~
### Connector.LookUp()
> return: `(FieldObject)int[]` 上9マスの情報(正⽅形状)

正⽅形状に上9マスの情報を取得します。

### Connector.LookDown()
> return: `(FieldObject)int[]` 下9マスの情報(正⽅形状)

正⽅形状に下9マスの情報を取得します。

### Connector.LookLeft()
> return: `(FieldObject)int[]` 左9マスの情報(正⽅形状)

正⽅形状に左9マスの情報を取得します。

### Connector.LookRight()
> return: `(FieldObject)int[]` 右9マスの情報(正⽅形状)

正⽅形状に右9マスの情報を取得します。

## Connector.Search~
### Connector.SearchUp()
> return: `(FieldObject)int[]` 上9マスの情報(直線状)

直線状に上9マスの情報を取得します。

### Connector.SearchDown()
> return: `(FieldObject)int[]` 下9マスの情報(直線状)

直線状に下9マスの情報を取得します。

### Connector.SearchLeft()
> return: `(FieldObject)int[]` 左9マスの情報(直線状)

直線状に左9マスの情報を取得します。

### Connector.SearchRight()
> return: `(FieldObject)int[]` 右9マスの情報(直線状)

直線状に右9マスの情報を取得します。

## Connector.Put~
### Connector.PutUp()
> return: `(FieldObject)int[]` 周囲9マスの情報

上にブロックを置きます。

### Connector.PutDown()
> return: `(FieldObject)int[]` 周囲9マスの情報

下にブロックを置きます。

### Connector.PutLeft()
> return: `(FieldObject)int[]` 周囲9マスの情報

左にブロックを置きます。

### Connector.PutRight()
> return: `(FieldObject)int[]` 周囲9マスの情報

右にブロックを置きます。
