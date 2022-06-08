Per personalizzare l'applicazione bisogna modificare il file "Config.pay" contenuto nella cartella "assets".

## Configurare il dominio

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

### Configurare l'url del servizio

Definire l'indirizzo di accesso pubblico "PUBLIC_ROOT_SERVICE" al servizio GovPay.

```javascript
...
    PUBLIC_ROOT_SERVICE: '/govpay/frontend/api/pagamento/rs/public/v2',
...
```

## Configurazione Singole Ente o Multi Ente

È possibile gestire con una singola installazione più enti in due modalità.

### Modalità multiente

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

### Multilingua

L'applicazione è configurabile anche gestire più lingue.

Tutto questo viene fatto tramite modificando il file "Config.pay" contenuto nella cartella "assets".

### Configurazione singolo o multi ente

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

> **NOTE**
>
> - L'attributo "value" è il codice fiscale dell'ente creditore
> - Il percorso base del "logo" è "assets/images/".

### Configurazioni lingue

L'applicazione è configurabile multilingua e nel caso siano presenti più lingue (come nell’esempio), sarà mostrato, nella barra in alto, un menu di scelta.

Al momento sono disponibili di default le lingue “it” e “en”, ma è possibile aggiungere altre lingue, definendole nella lista delle traduzioni e creando nella cartella “i18n” il file relativo (“it.json”, “en.json”).


```javascript
...
  function _traduzioni() {
    return [
      {
        language: 'Italiano',
        alpha2Code: 'it',
        alpha3Code: 'ita'
      },
      {
        language: 'English',
        alpha2Code: 'en',
        alpha3Code: 'eng'
      }
    ];
  }
...
```