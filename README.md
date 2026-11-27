# rar.github.io

Redirects for the TigoMonitor docs, which lived at
`rar.github.io/esphome-tigomonitor/` until the repo was renamed to
[RAR/tigomonitor](https://github.com/RAR/tigomonitor). GitHub doesn't
redirect a renamed repo's Pages address, so this user site answers the old
paths and sends them to [tigomonitor.overwattlabs.com](https://tigomonitor.overwattlabs.com/).

- `esphome-tigomonitor/**/index.html`: one page per old docs URL.
- `404.html`: anything else under `/esphome-tigomonitor/`, query and anchor kept.

**Never create a repo named `esphome-tigomonitor`.** GitHub's redirect from
the old name to RAR/tigomonitor, which every ESPHome config's
`external_components` and every Home Assistant app install still uses,
stops working the moment that name is taken again.
