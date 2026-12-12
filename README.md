![Lot Purge](https://raw.githubusercontent.com/exfador/exfador/fdb1a880080dd2e3558e6246f057c2256d9ee6ba/assets/cxh-auto_delete.png)

# Bulk listing removal for FunPay Cardinal

> [!CAUTION]
> **This affects every listing in the connected store.** Do not test this plugin on a live catalog.

## Check the scope first

If you want a list of IDs or need to change a subcategory filter, use [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/text-funpay-lot-lookup-231d.svg" alt="FunPay lot lookup" align="absmiddle">](https://github.com/exfador/fpc_find_id_lots). Those tasks do not require deleting listings.

The command registered by Lot Purge is `/delete_lots`. Review the [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/text-plugin-source-5431.svg" alt="plugin source" align="absmiddle">](delete_plugin.py) and keep a separate copy of the listing details before considering any catalog changes.
