# esa_feeder

[DMDATA.JP](https://dmdata.jp)経由で緊急地震速報（予報）を受け取ってSNSに投げるプログラム一式

## Flow

```mermaid
flowchart LR
  subgraph Japan Meteorological Agency
    J[EPOS]-->E[EEW System]
  end
    E-->D[DMDATA.JP]
  subgraph DM-D.S.S
    D
  end
  D--WebSocket-->N(guacamole)
  subgraph guacamole
    N--Pub-->Z((ZeroMQ))
    Z--Sub--> NN(guacamole2nostr) & NM(guacamole2mastodon) & NB(guacamole2bluesky) & NM2(guacamole2mixi2)
  end
  NN--WebSocket-->SN[nostr]
  NM--REST API-->SM[mastodon]
  NB--AT Protocol-->SB[bluesky]
  NM2--Connect RPC-->SM2[mixi2]
  subgraph SNS
    SN
    SM
    SB
    SM2
  end
```

## 投稿先

* mastodon
    * [@guacamole@fedi.matsuu.org](https://fedi.matsuu.org/@guacamole)
* nostr
    * [npub1guacamole7um9xvgfpax6yrk9tl3segxpgac67jx7cuttzqp7usem9sqavlhz](https://iris.to/npub1guacamole7um9xvgfpax6yrk9tl3segxpgac67jx7cuttzqp7usem9sqavlhz)
* bluesky
    * [@guacamole.bsky.social](https://bsky.app/profile/guacamole.bsky.social)
* mixi2
    * [@guacamole_eew](https://mixi.social/@guacamole_eew)

## References

* [緊急地震速報（地震動予報） | DMDATA.JP](https://dmdata.jp/docs/telegrams/ew09040)
* [気象庁防災情報XMLフォーマット　情報提供ページ](https://xml.kishou.go.jp/)
