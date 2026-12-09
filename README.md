# Rokso Home Assistant add-ons

Personal add-on repository.

[![Add repository to my Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Frokso%2Fha-addons)

Or in Home Assistant: Settings > Add-ons > Add-on store > (three dots) > Repositories, and paste
`https://github.com/rokso/ha-addons`.

## Add-ons

- **Actual Budget**: the official `actual-server` image, data kept in `/share/actualbudget`
  (reachable from the SSH add-on and included in HA backups), sync upload limits raised to 200 MB. HTTPS via a `config.json` in the data folder, see the add-on docs.
