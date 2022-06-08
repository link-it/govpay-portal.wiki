È possibile modifica alcuni elementi di layout come loghi ed immagini di sfondo per la sidebar e per la pagina di scelta (multiente).
È possibile aggiungere nella sidebar loghi e link a partner e/o informazioni del progetto.

```javascript
...
  function _assetsGestore() {
    return {
      Logo: {
        Small: 'logo.png',
        Full: 'logo.png',
        AltText: 'Logo'
      },
      Background: {
        Small: 'background-small.png',
        Full: 'background.png'
      },
      Partners: [
        {
          Logo: { Menu: 'govpay-powered.svg', AccessPanel: 'govpay-powered.svg', AltText: 'Logo GovPay' },
          Url: 'https://github.com/link-it/govpay'
        },
        {
          Logo: { Menu: 'partner-logo-double.png', AccessPanel: 'partner-logo-double-reverse.png', AltText: 'Logo partner double' },
          Url: ''
        },
        {
          Logo: { Menu: 'partner-logo.png', AccessPanel: 'partner-logo-reverse.png', AltText: 'Logo partner' },
          Url: ''
        }
      ],
      Configurazione: {
        Menu: {
          Infos: false,
          Partners: true,
          Govpay: true
        },
        AccessPanel: {
          Partners: true,
          Govpay: false,
          MenuLogo: true
        }
      },
      ProgettoGovPay: {
        Menu: {
          Logo: 'progetto-govpay.png',
          Url: 'https://github.com/link-it/govpay',
          AltText: 'Logo Progetto GovPay'
        },
        AccessPanel: {
          Logo: 'govpay-reverse.svg',
          Url: 'https://github.com/link-it/govpay',
          AltText: 'Logo GovPay'
        }
      }
    };
  }
...
```

Il percorso delle immagini (Logo, Background) è relativo alla cartella “assets/images”. 
