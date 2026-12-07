<h1 align="center">
  <img src="https://mixdive.com/assets/logo/png/icon-color-512.png" width="72" alt="">
  <br>mixdive.
</h1>

<p align="center">
  <b>Product analytics you run on your own servers. Free and open source.</b><br>
  Send an event, and its report screen is already there.
</p>

<p align="center">
  <a href="https://mixdive.com/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=header">Website</a> ·
  <a href="https://docs.mixdive.com/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=header">Documentation</a> ·
  <a href="https://github.com/mixdive/mixdive">Source code</a> ·
  <a href="https://demo.mixdive.com/">Live demo</a> ·
  <a href="https://mixdive.com/roadmap/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=header">Roadmap</a>
</p>

[![An event's report in the Mixdive console: totals, daily trend, top customers, top products and a breakdown by payment method](https://raw.githubusercontent.com/mixdive/mixdive/main/docs/screenshots/event-report.webp)](https://mixdive.com/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=hero)

<p align="center"><i>An event's report. Mixdive is free and open source, and you run it yourself: <a href="https://docs.mixdive.com/operate/install/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=hero">install it</a>, <a href="https://github.com/mixdive/mixdive">read the code</a>, or <a href="https://demo.mixdive.com/">open the live demo</a> and click through a made-up store.</i></p>

## Insight or ownership? You shouldn't have to choose

Most analytics tools ask you to pick one. Ship your users' behaviour to
somebody else's servers, or work blind. Mixdive is the third answer: the
reports, on a machine you control.

**Your users' data never leaves your infrastructure.** No vendor keeps a copy
of who your users are or what they did, us included. Teams in regulated
industries, and anyone whose data simply cannot go to a third party, tend to
arrive for exactly this reason.

**Free, with nothing held back.** The server is open source under the
AGPL-3.0. Every feature is in the code, with no paid edition and no limit on
events, projects or people. What it costs is the machine it runs on.

**Nothing to define first.** Send an event and its report screen exists.
Properties register themselves the first time they show up, so a new field
is one click from a breakdown instead of a ticket for somebody else.

**Built for teams.** One organization per server with owners, admins and
members, as many projects as you need, and no project able to see another's
data.

**You don't need a data team.** The screens answer what a product person
actually asks: which events happen, who does them, how often, and what each
person did.

## Get started

Prefer to look before you install? [The live demo](https://demo.mixdive.com/)
is a running Mixdive with an imaginary online store in it. Its sign-in form is
already filled in, and nothing you change there is saved.

One file starts everything: Mixdive, a MongoDB and a proxy that handles HTTPS.

```bash
curl -O https://docs.mixdive.com/compose.yaml
docker compose up -d
```

Open `http://localhost:8080`. A one-time setup form asks for your
organization, its first project, the address your apps will send to and your
own account, and then you are in the console. The image is
[`mixdive/mixdive`](https://hub.docker.com/r/mixdive/mixdive) on Docker Hub,
for amd64 and arm64. Would rather build it yourself? The source is
[github.com/mixdive/mixdive](https://github.com/mixdive/mixdive).

Start here:
[Install](https://docs.mixdive.com/operate/install/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=install)
·
[Quick start](https://docs.mixdive.com/start/quick-start/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=quickstart)
·
[Build from source](https://docs.mixdive.com/operate/install/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=source#build-from-source)
·
[Concepts](https://docs.mixdive.com/concepts/events/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=concepts)

## Sending data

| | |
|---|---|
| [**Web tag**](https://docs.mixdive.com/integrations/web-tag/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=integrations) | One line on your site. Visitors, sessions and page views count themselves. |
| [**React**](https://docs.mixdive.com/integrations/react/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=integrations) | A provider, a hook, router-driven page views. |
| [**Next.js**](https://docs.mixdive.com/integrations/nextjs/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=integrations) | One line in the root layout, plus events from Server Actions and Route Handlers. |
| [**Node.js**](https://docs.mixdive.com/integrations/node/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=integrations) | Events, profiles and records from JavaScript servers and edge functions. |
| [**Go SDK**](https://docs.mixdive.com/integrations/go-sdk/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=integrations) | Fire-and-forget tracking from your backend. |
| [**Google Tag Manager**](https://docs.mixdive.com/integrations/google-tag-manager/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=integrations) | A gallery template, no code deploy. |
| [**HTTP API**](https://docs.mixdive.com/integrations/http-api/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=integrations) | Anything that can POST JSON. |

More SDKs are coming. If yours is missing, write to hello@mixdive.com and it
moves up the list.

## Repositories here

| Repository | What it is |
|---|---|
| [mixdive](https://github.com/mixdive/mixdive) | The Mixdive server and its console. All of Mixdive is in this one repository. |
| [mixdive-js](https://github.com/mixdive/mixdive-js) | The JavaScript SDKs: [`@mixdive/browser`](https://www.npmjs.com/package/@mixdive/browser) for any website, [`@mixdive/react`](https://www.npmjs.com/package/@mixdive/react) for React apps, [`@mixdive/next`](https://www.npmjs.com/package/@mixdive/next) for Next.js and [`@mixdive/node`](https://www.npmjs.com/package/@mixdive/node) for servers. |
| [mixdive-go](https://github.com/mixdive/mixdive-go) | The Go SDK. Fire-and-forget, zero dependencies. |
| [mixdive-gtm](https://github.com/mixdive/mixdive-gtm) | The Google Tag Manager tag template. |
| [feedback-platform](https://github.com/mixdive/feedback-platform) | The Feedback Portal: open-source, self-hosted feedback with voting and a changelog. |
| [mixdive-feedback-go](https://github.com/mixdive/mixdive-feedback-go) | The Feedback Portal's Go SDK, for signing your users into the portal. |

The Mixdive server is open source under the AGPL-3.0, and its image is on
[Docker Hub](https://hub.docker.com/r/mixdive/mixdive). The SDKs and the tag
template are Apache-2.0. The Feedback Portal is MIT.

## Follow along

Mixdive is built in the open.

- [Roadmap](https://mixdive.com/roadmap/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=roadmap) on mixdive.com
- [Devlog](https://mixdive.com/blog/?utm_source=github&utm_medium=referral&utm_campaign=org_profile&utm_content=devlog) on mixdive.com
- [Email updates](https://buttondown.com/mixdive) when something ships
- [@mixdive on X](https://x.com/mixdive) · [LinkedIn](https://www.linkedin.com/company/mixdive)

Running a real product with data that cannot go to a third party? A few lines
to hello@mixdive.com is enough, and a person answers.

---

**Also from Mixdive:** the [Feedback Portal](https://feedback.mixdive.com), a
self-hosted place for your customers to submit and vote on feedback, with an
admin console for triage, releases and a public changelog.
