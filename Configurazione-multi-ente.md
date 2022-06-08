È possibile gestire con una singola installazione più enti in due modalità.

In questo caso il portale è unico e l'utente ha la possibilità di scegliere l'ente con cui operare.

In questo caso è necessario configurare più di un dominio come segue:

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

Se l'elenco dei domini contiene più di un ente l'applicazione visualizzerà una pagina di scelta dell'ente/dominio da cui iniziare, ma sarà sempre possibile cambiare ente/dominio con il menu a scelta il alto a sinistra.

### Modalità sottodominio

È possibile utilizzare una stessa installazione per più domini di terzo livello. In questo caso è necessario creare una configurazione chiamata “Config@name.pay” dove “name" è il nome del dominio di terzo livello (name.dominio.it). Va create anche la cartella delle traduzioni per il sottodominio: “i18n@name”.

