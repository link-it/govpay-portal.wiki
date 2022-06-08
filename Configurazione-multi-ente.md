È possibile gestire con una singola installazione più enti in due modalità: Multiente e Sottodominio.

## Multiente

Configurare la lista dei dominio da gestire come segue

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
      },
      {
        label: 'Comune Dimostrativo 2',
        value: '09876543210', // Codice fiscale ente
        logo: 'logo-comune-dimostrativo-2.png',
        altText: 'Comune Dimostrativo 2',
        href: 'https://www.comune-dimostrativo-2.it/'
      }
    ];
  }
...
```

All’avvio verrà mostrata all'utente una pagina di scelta dell'ente su cui operare.


### Modalità sottodominio

È possibile utilizzare una stessa installazione per più domini di terzo livello. In questo caso è necessario creare una configurazione chiamata “Config@name.pay” dove “name" è il nome del dominio di terzo livello (name.dominio.it). Va create anche la cartella delle traduzioni per il sottodominio: “i18n@name”.

