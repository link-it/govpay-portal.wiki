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