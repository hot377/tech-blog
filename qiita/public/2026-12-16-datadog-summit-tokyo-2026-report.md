---
title: 【Datadog Summit Tokyo 2026】参加メモ
tags:
  - Datadog
  - observability
  - SRE
  - SLO
  - AI
private: false
updated_at: '2026-12-17T23:42:33+09:00'
id: 57e62072ce07e620dad3
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

Datadog Summit Tokyo 2026に参加してきました！！
ゆるく感想とか書いていきます！

- イベント名：Datadog Summit Tokyo 2026
- 開催日時：2026年12月16日 09:00〜17:30
- 場所：グランド ハイアット 東京

https://events.datadoghq.com/ja/summits/datadog-summit-tokyo/

## この記事で学べること

- Datadog初心者がイベントに参加した感想

## 想定読者

- Datadog初心者
- Datadogのイベントに興味がある人

## セッション1: おでかけネットを支えるオブザーバビリティ：3 PillarsとDEMで変わった運用と障害対応

### 課題

- ユーザー体験とシステムが繋がらない（ログが分散している など）
- アラートが多く、重要なアラートが埋もれる
- 監視を自分たちで決められず、ベンダー任せになっていた
- アラートの真偽を毎回オペレーターが判断していた（うちと同じ）

### 取り組み

- アラートはユーザー影響があるものだけに限定
- システムの内側と外側を見る方針で Datadog を導入
- Datadog の AI アシスタント Bits AI に聞きながら監視を内製化
- Synthetics の使い分け
  - 画面表示の確認だけのフロー → API テスト（HTTP テスト）
  - 画面遷移があるフロー → ブラウザテスト
- Bits AI で Workflow を内製してナレッジを確かめる
- 偽陽性チェックの通知を自動化
  - Monitor → Workflow → Synthetics を実行し、結果に応じてコールするか静観するかを分岐

https://www.datadoghq.com/ja/newsroom/press-releases/datadog-j-wits-2026-06/

## セッション2: AIを価値創出と運用高度化へ：タップルが進めるプロダクト開発と継続改善

- LLM で分析するのは AI が提案した内容まで。ユーザーが実際に保存した内容は分析しない（ここは重要かも）
- 「定型作業 × コンテキスト × フック」が組み合わさるものは AI で自動化する方針
  - 毎回誰かがやらなければいけない作業で、MCP で AI にコンテキストを渡せて、明確なフックがあれば自動化できるじゃん！！

## Bits Autonomous Operations のデモ

### 概要

- アラートをトリガーにコンテキストを読み込み、原因分析と改善提案をおこなってくれる
- Synthetics や Monitor などに紐づけて使う
- コンテキストには GitHub のリポジトリなども含めることができる
- 対象とする Monitor は個別に選ぶことも、タグで制御することもできる

### 気になった点

- コンテキストのスコープは組織単位。アカウント単位で制御できないため、調査に関係のないリポジトリなども勝手に見てしまいそう

## セッション3: SLOとモダンなアラート設計の実践

無駄なアラートが出ていないということがすごく印象的だった。
うちも狼少年アラートが課題になっているので最適化したい！
