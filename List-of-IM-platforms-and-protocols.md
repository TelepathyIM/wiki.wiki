# Open or documented protocols

## GSM
- Telepathy CM (Qt): [telepathy-ofono](https://github.com/ubports/telepathy-ofono) (see also: [Fragmentation story s01e03](https://github.com/TelepathyIM/telepathy-qt/wiki/Connection-Managers#fragmentation-story-s01e03))
- Telepathy CM (glib): [telepathy-ring](https://git.merproject.org/mer-core/telepathy-ring)

## SIP
- Telepathy CM (glib): [telepathy-rakia](https://github.com/TelepathyIM/telepathy-rakia)
- Telepathy CM (Qt): [telepathy-resiprocate](https://github.com/resiprocate/resiprocate/tree/master/apps/telepathy)

## XMPP (Jabber)
- Telepathy CM (Qt): [telepathy-nonsense](https://github.com/TelepathyIM/telepathy-nonsense)
- Telepathy CM (glib): [telepathy-gabble](https://github.com/TelepathyIM/telepathy-glib)
- Protocol description: https://xmpp.org/extensions

## Telegram (MTProto)
- Telepathy CM (Qt): [telepathy-morse](https://github.com/TelepathyIM/telepathy-morse)
- Protocol description: https://core.telegram.org

## Delta Chat
- Telepathy CM: https://code.ur.gs/lupine/telepathy-padfoot/
- Protocol description: https://github.com/deltachat/deltachat-core-rust/blob/master/spec.md
- Notable KDE/Qt client implementation: https://git.sr.ht/~link2xt/kdeltachat 


## Matrix (Riot)
- Telepathy CM (Qt): [telepathy-tank](https://github.com/TelepathyIM/telepathy-tank)
- Protocol description: https://matrix.org/docs/spec

## IRC
- Telepathy CM (glib): [telepathy-idle](https://github.com/TelepathyIM/telepathy-idle)
- Protocol description: http://www.irchelp.org/protocol/rfc

## Gitter
- Telepathy CM: does not exist
- Protocol description: https://developer.gitter.im/docs/messages-resource

## Slack
- Telepathy CM: does not exist
- Protocol description: https://api.slack.com/messaging

## Tox
- Telepathy CM (Vala): [telepathy-poison](telepathy-poison)
- Protocol description: https://toktok.ltd/spec.html

## VK.com
- Telepathy CM: does not exist
- Protocol description: https://vk.com/dev/messages

## Mattermost
- Telepathy CM: does not exist
- Protocol description: https://api.mattermost.com

## Mumble
- Telepathy CM: does not exist
- Official client source code: [github.com/mumble-voip/mumble](https://github.com/mumble-voip/mumble/tree/master/src/mumble) (C++/Qt)

## Rocket.Chat
- Telepathy CM: does not exist
- Protocol description: https://rocket.chat/docs/developer-guides/rest-api/chat

## Briar
- Telepathy CM: does not exist
- Protocol description: https://code.briarproject.org/briar/briar-spec

# Proprietary and/or adverse protocols

The purpose of the section is to show that Telepathy IM project participants know about mentioned protocols existence or even thought about supporting them but faced non-technical issues.

The morning sun never lasts a day, and licensing politics is not an exception for that principle. While protocols and platforms licensing and business models issues are not the task for Telepathy IM project itself, it could be handy to monitor proprietary and adverse protocols too.

Moreover, it's always a question of time and other resources to reverse engineer needed solutions if somebody is brave enough.

## WhatsApp / Instagram / Facebook

WhatsApp / Instagram third-party clients are not permitted, and it is permanently banning those who continue to do so.

## Discord

While Discord has [Developer Portal with API Documentation](https://discordapp.com/developers/docs/intro) and [claims they love open source](https://discordapp.com/open-source), their public API is available for bots only. No known plans about opening custom clients registration.

## Google Duo and Google Allo

[No public API available](https://developers.google.com/apis-explorer/#p/)