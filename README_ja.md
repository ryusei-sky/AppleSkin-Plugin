# AppleSkin Plugin

<table>
	<thead>
		<tr>
			<th align="center"><a href="README.md">English</a></th>
			<th align="center">日本語</th>
		</tr>
	</thead>
</table>

PaperサーバーでAppleSkinの隠し満腹度や疲労度をクライアントと同期するプラグインです！！

## 対応環境

- Minecraft 1.21.11 ～ 26.3 (1.21.11未満はうごかないけど 要望があれば作るかも)
- Java 21+
- Paper

## なんで作った

自鯖でAppleSkinのサーバー同期プラグインを入れようと思って、なんかいいプラグインないかなーって探してたんですけど、
配布されてるAppleSkinの同期プラグインは古い実装してて、今のAppleSkinだとうまく動かなかったんですよね

しかも、ネットに転がってるAppleSkin系のプラグインがめっちゃ少なかったので、人気プラグイン作れるかも！と思って作りました

## 実装内容

- 隠し満腹度の同期
- 疲労度の同期
- 自然回復の有効・無効状態の同期（ゲームルール）

## ダウンロード

- [GitHub Releases](https://github.com/ryusei-sky/appleskin-plugin/releases)
- [Modrinth](https://modrinth.com/plugin/appleskin-plugin)

## Build

```bash
git clone https://github.com/ryusei-sky/appleskin-plugin.git
cd appleskin-plugin
mvn clean package
```
