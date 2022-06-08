Per personalizzare l'applicazione bisogna modificare il file "Config.pay" contenuto nella cartella "assets".

## Configurare il dominio

Il primo passo da fare è definire il dominio o i domini su cui operare.

Il portale è configurabile come:
    * [Singolo ente](https://github.com/link-it/govpay-portal/wiki/Configurazione-singolo-ente)
    * [Multi ente](https://github.com/link-it/govpay-portal/wiki/Configurazione-multi-ente)

### Configurare l'url del servizio

Definire l'indirizzo di accesso pubblico "PUBLIC_ROOT_SERVICE" al servizio GovPay.

```javascript
...
    PUBLIC_ROOT_SERVICE: '/govpay/frontend/api/pagamento/rs/public/v2',
...
```
