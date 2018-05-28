Klíče pro generování tokenů nejsou součástí repozitáře projektu a nastavují se lokálně v konfiguračním souboru local.neon.

### Nastavení na lokálu

Dvojici klíčů jednodušše vygenerujeme přes následující příkaz. Příkaz bude vyžadovat vyplnění různých výdajů, které stačí odentrovat.

```bash
openssl req -new -x509 -nodes -out public_access_public_key.pem -keyout public_access_private_key.pem
```

Výsledkem jsou soubory public_access_public_key.pem a public_access_private_key.pem, které musíme zaregistrovat v aplikaci v souboru local.neon.

```yaml
pdPublicAccess:
 	privateKey: %appDir%/../keys/public_access_private_key.pem
 	publicKey: %appDir%/../keys/public_access_public_key.pem
```
