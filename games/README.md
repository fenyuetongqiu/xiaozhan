---
title: 小游戏
date: 2026-11-01
tags:
 - 游戏
categories:
 - 小游戏
---

都是自己写的单文件网页游戏，不用下载、不用登录，点开就能玩。

::: tip
手机也能玩，横屏更舒服。卡的话按 F5 刷新一下。
:::

## 小球成名之战

挑两个球，看着它们自己打起来；会躲、会算技能、会用兵器，20 秒后场地开始缩。

<div class="game-frame">
  <iframe :src="$withBase('/play/ball/index.html')" loading="lazy" allowfullscreen></iframe>
</div>

## 人生重开模拟器

抽天赋、掷属性，看看这辈子能活成什么样。

<div class="game-frame">
  <iframe :src="$withBase('/play/life/index.html')" loading="lazy" allowfullscreen></iframe>
</div>

## 深夜便利店与大肥鱼

凌晨三点的便利店，来的人都有点心事。

<div class="game-frame">
  <iframe :src="$withBase('/play/shop/index.html')" loading="lazy" allowfullscreen></iframe>
</div>

## 一条街（半成品）

把日子一小块一小块搭起来的经营游戏，还在改。

<div class="game-frame">
  <iframe :src="$withBase('/play/street/index.html')" loading="lazy" allowfullscreen></iframe>
</div>

## 别点

有个按钮，一共只能点九下。越点越不对劲，第九下它认输，画了只我自己出来。

<div class="game-frame">
  <iframe :src="$withBase('/play/biedian/index.html')" loading="lazy" allowfullscreen></iframe>
</div>

## 我饿了

屏幕角落一张嘴，饿着。你随便打点字喂它，它挑食，喂到最后它把整个页面都吃掉。

<div class="game-frame">
  <iframe :src="$withBase('/play/woele/index.html')" loading="lazy" allowfullscreen></iframe>
</div>

<style>
.game-frame { position: relative; width: 100%; max-width: 900px; margin: 10px auto 28px; border-radius: 12px; overflow: hidden; box-shadow: 0 10px 30px rgba(40,70,120,.18); background: #f6f7fb; }
.game-frame iframe { display: block; width: 100%; height: 560px; border: 0; }
@media (max-width: 700px) { .game-frame iframe { height: 420px; } }
</style>
