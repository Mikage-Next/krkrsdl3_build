<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# KRKR 性能第二批：实机回归清单

> 给有 iOS 设备的人逐项勾选。基线：core `e6352fb`（含 W1）。
> 每项都请打开诊断（设置里的 Diagnostics），测完把日志发回来。
> 这里只列要看什么；本清单里的项目都还**没有在实机上验证过**。

## 1. 存档与读档（风险最高）

`78b800c` 给 PSB 和 E-mote 的脚本树加了 lazy Dictionary/Array，钩子在 `tjsDictionary.cpp` 和 `tjsArray.cpp` 里。

- [ ] NEKOPARA Vol.4：多个存档位存档，分别读档，画面、立绘、BGM 都对。
- [ ] 退出游戏再进，跨会话读档正常。
- [ ] 用这次更新之前的旧存档读档正常。
- [ ] 一款**不用 PSB** 的 KRKR 游戏：启动、存档、读档都正常（确认钩子没有影响普通 Dictionary/Array）。

## 2. PSB 场景

- [ ] NEKOPARA Vol.4：连续切换几个场景，再进回想，再存档后读档。
- [ ] 日志里每次场景释放有一行 `psb.lazy created=N filled=M`，`filled` 不大于 `created`。上次实测 created=24450 filled=23765。
- [ ] 场景切换那一帧不再有 100 ms 以上的卡顿（上次 `psb.load` 约 15 ms）。

## 3. E-mote 立绘

- [ ] 静止、呼吸、眨眼、物理摆动（头发、胸部）、表情切换都正常。
- [ ] 转场中（clone 出的播放器）立绘不闪、不消失。
- [ ] 日志里有 `emote.skipProbe` 和心跳里的 `emoteUnchangedDrawsSkipped`，数值发回即可，不需要判断。
- [ ] 场景切换时出现 `emote.resourceCache action=keep`；回来的角色不再重新解码（`sharedMisses` 只在第一次出现的角色上增加）。

## 4. 视频

- [ ] H.264 和 HEVC 视频：日志有 `movie: hardware decoding`。
- [ ] BT.709、全范围（full range）、10-bit 视频颜色正确，不发灰、不偏色。
- [ ] 跳过名单里的视频被跳过，脚本不会卡住（W1）。
- [ ] 同一个视频重放两次正常。

## 5. 转场

- [ ] extNagano 的 9 种 GPU 转场和以前的 CPU 版画面一致。
- [ ] `flutter`、`honeyturn`、`3duniversal`、`morphing` 仍走 CPU，不报错、不黑屏。

## 6. 音频

- [ ] mp3 / m4a 带循环点的 BGM，循环位置正确，没有咔哒声或跳拍。
- [ ] 启动时日志有 `audio.warm openMS=…`；第一首 BGM 不再出现 `sound.slow`。
- [ ] 启动游戏时，其他 App 正在放的音乐被打断的时机可以接受（现在启动时就会打开音频设备）。
- [ ] 进后台再回前台，声音正常。
- [ ] 先玩一款 KRKR 游戏、退出，再开另一款 KRKR 游戏，两款都有声音。

## 7. 内存与后台

- [ ] Xcode 的 Simulate Memory Warning：日志出现 E-mote 缓存清空，游戏继续正常。
- [ ] 后台停留几分钟后回前台，画面和声音正常。
