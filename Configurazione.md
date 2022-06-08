## Configurazione iniziale

Per personalizzaze l'applicazione bisogna modifcare il file "Config.pay" contenuto nella cartella "assets".

### 1 - Configurare il dominio

Il primo passo da fare è definire il dominio di lavoro. Il dominio è l'ente definito in GovPay ed il "value" è il codice fiscel dell'ente.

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

### 2 - Configurare l'url del servizio

Definire l'indirizzo di accesso pubblico "PUBLIC_ROOT_SERVICE" al servizio GovPay.

```javascript
...
    PUBLIC_ROOT_SERVICE: '/govpay/frontend/api/pagamento/rs/public/v2',
...
```

## Configurazione Singole Ente o Multi Ente

È possibile gestire con una singola installazione più enti in due modalità.

### Modalità multitenant

In questo caso il portale è unico e l'utente ha l apossibilità di scegliere l'ente con cui operare.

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

È possibile Sottodominio dell'ente "sottodominio.dominio.it" ed in questo caso il file di configurazione che viene cercato è "Config@sottodominio.pay".


### Multiligua

L'applicazione è configurabile anche gestire più lingue.

Tutto questo viene fatto tramite modificando il file "Config.pay" contenuto nella cartella "assets".

### Configurazione singolo o multi ente

```javascript
...
  global.PayConfig = {
    ...
    DOMINI: _elencoDomini(),
    ...
  };
...
```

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

L'applicazione è configurabile multingua e nel caso siano presenti più lingue, sarà mostrato il menu di scelta della lingua.

```javascript
...
  global.PayConfig = {
    ...
    LINGUE: _traduzioni(),
    ...
  };
...
```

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