# Configurare il dominio

Il primo passo da fare è definire il dominio di lavoro.

```javascript
...
  function _elencoDomini() {
    return [
      {
        label: 'Comune Dimostrativo',
        value: '01234567890', // Codice fiscale ente
        logo: 'logo-comune-dimostrativo.png',
        altText: 'Comune Dimostrativo',
        href: 'https://www.comune-dimostrativo.it/'
      }
    ];
  }
...
```

Il campo “value” è il codice fiscale dell’ente configurato in GovPay.
Il file immagine del “logo” deve essere posizionato nella cartella “assets/images/domini”.

