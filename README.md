# FlexyConsent CMP for Google Tag Manager

This is a Tag Manager tag for FlexyConsent, a consent management platform. It shows your visitors a consent
banner and tells Google's tags what they chose. You set it up in Tag Manager, without editing your site's code.

What it does for you:

- Before your other tags run, it sets Google Consent Mode to the defaults you pick. Out of the box, everything is denied
  except functionality storage.
- It loads the FlexyConsent banner, in the visitor's language (58 languages).
- When the visitor answers, it passes the answer to Google's tags. It does this again if they change their mind later.
- It keeps the answer for their next pages, so they are not asked on every page.

## Who can use it

Any website that runs a Tag Manager **web** container. You need:

- Permission to edit that container.
- A FlexyConsent account. The Free plan has every feature, shows a small "Powered by FlexyConsent" link, and limits
  support to bug reports. Paid plans remove the link, and add e-mail support and your own logo. To only try the tag, you
  can use the demo ID below instead of an account.

It is not the best choice if:

- **You can edit your page source.** Put the FlexyConsent snippet right after `<head>` instead. A script in the head can
  hold trackers back from the first byte, and a script loaded by Tag Manager starts later. You can still use this tag
  beside the snippet, as long as the snippet is above the container: untick the tag's first setting.
- **Your site runs on Shopify, WordPress, PrestaShop or Magento.** FlexyConsent has its own app or module for each.
- **You need a server-side, AMP or mobile app container.** This tag runs in web containers only.

**Regions.** In your FlexyConsent project you choose, for each region, whether the banner runs and whether it uses IAB TCF:
the EU/EEA/UK, Switzerland, the United States (national plus 16 state laws, through IAB GPP), Canada, Quebec, Türkiye,
Brazil, South Africa, Japan, Australia, South Korea, Thailand, India, and all other countries. Switzerland's IAB TCF setting
follows the EU/EEA/UK one, and Quebec follows Canada until you set it apart.

## Try it with no FlexyConsent account

You need a Tag Manager container and a page that has it installed. If you have no such page, paste Tag Manager's
install snippet (**Admin > Install Google Tag Manager**) into a blank `test.html`, run `python3 -m http.server 8080`
in that folder, and use `http://localhost:8080/test.html`. Use a page with no other consent tool on it, because
FlexyConsent steps aside when it finds one.

**Set it up.** The template is not in the Community Template Gallery yet, so you import it.

1. Open [template.tpl](template.tpl) in this repository and use **Download raw file**.
2. In Tag Manager, go to **Templates > Tag Templates > New**.
3. Open the menu at the top right (⋮), choose **Import**, select the file, and click **Save**.
4. Go to **Tags > New > Tag Configuration** and choose **FlexyConsent CMP** under Custom.
5. In **Consent script ID or URL**, enter the demo ID: `f39e68dab95810b0831d5fe96d9277c9f0b08a25`
6. Under **Triggering**, choose **Consent Initialization - All Pages**. Do not use All Pages, which runs too late.
7. Save the tag.

**See it work.** Click **Preview**, enter your page's address and click **Connect**. Nothing is published, and your
visitors see nothing.

The button names below are for an English browser. The banner follows your browser's language.

| Do this | Look here in Tag Assistant | You should see |
|---|---|---|
| Let the page open, and do not answer | In the **Summary** list, the earliest consent event (**Consent Initialization**). The **FlexyConsent CMP** tag has fired. Then the **Consent** tab, **On-page Default** column | Every type denied, except `functionality_storage` granted |
| Click **Accept All Cookies** (or **Accept All**) | The newest **Consent** event, **Consent** tab, **On-page Update** column | All seven types granted |
| Click the green shield at the bottom left, then **Reject All** | The newest **Consent** event, same column | Every type denied, except `functionality_storage` granted. No reload needed |
| Reload the page | The same column | No banner, and your last answer |

What you will notice:

- **The banner depends on where you are.** In the EU/EEA/UK and Switzerland you get a first screen with Accept All
  Cookies, Reject All Cookies and Preferences. Elsewhere you get a list of cookie categories with Accept All, Reject All
  and Save and Accept. It goes by your IP address, so Chrome's location setting does not change it.

**If something looks wrong:**

- No banner: you may have answered already on this site (try a private window), the page may have another consent tool,
  or an ad blocker may be stopping the script.
- The tag shows as failed: the ID is not the 40-character ID, or the script could not load. The tag writes the reason
  to the browser console during Preview.

The demo works on any website, but it knows nothing about yours. It holds none of your trackers back and only shows
the banner and the consent signals. Answers given on the demo, and the addresses of the pages they were given on, are
stored in the demo project's records like any visitor's, so do not try it on a private page. Do not publish a container
with the demo ID.

## Use it on your own site

1. [Sign up](https://panel.flexyconsent.com/consent/panel/views/register.jsp). The Free plan is enough.
2. Enter your website's domain. The next screen shows your **Page Code**. You can find it again later under
   **Templates > Page Code**.
3. Copy the script address from that code, or only the 40-character ID at the end of it. Do not copy the whole `<script>`
   tag.
4. Follow the setup steps above with your own ID.
5. Add every domain the tag runs on under **Websites**. The banner shows only on domains listed in your project.
6. In your project, under **Template Settings > Consent & Privacy**, check the regions and **Relaxed mode**. If
   **Google & Microsoft Consent Mode** is on there too, its script also sends Consent Mode commands, which can replace this
   tag's rows with no region, and its own ads data redaction and URL passthrough options. Set them the same in both places,
   or switch Consent Mode off there. Switching it off also stops the signals it sends to Microsoft UET, Microsoft Clarity and Meta.
7. Check it in Preview, then click **Submit** in Tag Manager to publish.

FlexyConsent then scans your site and lists its trackers in the banner. You can edit the list in your project. Once the
script has loaded, it can hold those trackers back until the visitor agrees.

## The settings

- **Load the FlexyConsent script from this tag:** leave ticked if Tag Manager is the only thing installed on your site.
  Untick it if the snippet is already in your page source, above the Tag Manager container.
- **Consent script ID or URL:** your 40-character ID, or the whole script address.
- **Default consent state:** what Google's tags may do before the visitor answers. Add a row for a region that needs
  different defaults. Regions without a row keep everything denied except functionality storage. A row with a blank Region
  replaces that default.
- **Wait for update (milliseconds):** how long Google's tags wait for the answer before they use the defaults. Use at
  least 500, which usually covers a returning visitor whose browser has the script cached. Raise it towards 2000 for
  visitors on slow connections.
- **Redact ads data when ad storage is denied:** Google Ads and Floodlight tags remove ad click identifiers from their
  requests. On by default.
- **Pass ad click and session information in URLs when storage is denied:** Google's tags carry this information from
  page to page in your URLs. Off by default.

## What it does not do

- **It is not legal advice, and it does not guarantee compliance with any law.** You decide the defaults, the regions and
  the wording, and you should check them with your own adviser. That includes Relaxed mode.
- **It cannot stop what runs before it.** A tracker hard-coded in your page above the container runs before the visitor
  is asked. Remove it, move it into Tag Manager, or use the snippet in the page head.
- **Google's tags read Consent Mode. Most other tags do not.** For a non-Google tag in your container, use Tag Manager's
  additional consent checks in that tag's settings.
- **"Denied" does not mean Google's tags stay silent.** They still load and can send requests without cookies. That is how
  Consent Mode works.
- **If the script cannot load, the defaults stay in place** and the visitor sees no banner.
- **Where your project shows no banner, nobody answers,** so the tag's defaults stay. Add a row for that region if you want
  something else there.

## Support

- Documentation: <https://flexyconsent.com/docs/google-tag-manager/>
- Email: <developer@flexyconsent.com>
- Bugs in this template: the issues on this repository

FlexyConsent (Westcoast Technology Limited) is certified by Google, where it is listed as Flexy Consent, and by IAB Europe
and IAB Canada (CMP ID 317). It supports IAB TCF 2.4 and IAB GPP v1.1.

## Technical notes for reviewers

**APIs.** The tag calls `setDefaultConsentState` and `updateConsentState`, never `gtag('consent', …)`. If the project's
Consent Mode is on, the FlexyConsent script, which this tag can load, also sends its own `gtag` consent commands. With that
setting off, only the tag's commands remain. The tag also uses `gtagSet`, `injectScript`, `copyFromWindow`, `callInWindow`,
`templateStorage`, `makeNumber` and `logToConsole`.

**Trigger.** Consent Initialization - All Pages. Every default the tag sets carries `wait_for_update`. Its updates do not.

**Order.** FlexyConsent's Google developer ID (`developer_id.dY2JlOW`), then options, then defaults, then subscribe, then load the script. If the script fails, the defaults are already set.

**Where the answer comes from.** The script defines `window.__fcapi` as soon as it parses. The tag subscribes with
`__fcapi('addEventListener', …)`; see the [publisher API](https://flexyconsent.com/docs/publisher-api/). It sends no update
until the event says the visitor has answered. It then reads `window._fc_gcm`: the seven consent types, as the page
computed them from the visitor's cookie categories and IAB TCF purposes. A page without `_fc_gcm` falls back to the
cookie categories in the event.

**Permissions.**

| Permission | Scope | Why |
|---|---|---|
| `access_consent` | Write the seven consent types; read none | Set the defaults and the updates |
| `inject_script` | `https://flexyconsent.com/d/*` | Load the FlexyConsent script |
| `access_globals` | `__fcapi` read and execute, `_fc_gcm` read | Subscribe to the answer, and read it |
| `write_data_layer` | `developer_id.dY2JlOW`, `ads_data_redaction`, `url_passthrough` | `gtagSet` needs it for FlexyConsent's Google developer ID and the two options |
| `access_template_storage` | The tag uses one key, `fcBound` | Subscribe only once per page |
| `logging` | Debug only | Explain a problem during Preview |

**Tests.** The template holds 15 scenarios. Open it in the Template Editor, then **Tests > Run Tests**. We have also run the
tag in a real browser on unrelated hosts against the demo script, with Tag Manager's APIs emulated. We checked the banner and
the consent values on both of the script's answer paths, and in five regions.

**Licence.** Apache 2.0; see [LICENSE](LICENSE).
