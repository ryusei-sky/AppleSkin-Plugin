# AppleSkin Plugin

<table>
	<thead>
		<tr>
			<th align="center">English</th>
			<th align="center"><a href="README_ja.md">日本語</a></th>
		</tr>
	</thead>
</table>

A plugin that syncs saturation and exhaustion between Paper servers and clients using AppleSkin!!

## Supported Environments

- Minecraft 1.21.11 – 26.x (Versions below 1.21.11 are not supported, but I might add support if requested!)
- Java 21+
- Paper

## Why did I make this?

I wanted to add an AppleSkin synchronization plugin to my own server, so I started looking around for a good one

However, the AppleSkin synchronization plugins available were using outdated implementations, so they didn't work properly with the latest versions of AppleSkin

On top of that, there weren't many AppleSkin-related plugins out there, so I thought, "Hey, maybe I can make a popular plugin out of this!" and decided to make my own

## Features

- Synchronizes saturation
- Synchronizes exhaustion
- Synchronizes natural regeneration status (gamerule)

## Download

- [GitHub Releases](https://github.com/ryusei-sky/appleskin-plugin/releases)
- [Modrinth](https://modrinth.com/plugin/appleskin-plugin)

## Build

```bash
git clone https://github.com/ryusei-sky/appleskin-plugin.git
cd appleskin-plugin
mvn clean package
```
