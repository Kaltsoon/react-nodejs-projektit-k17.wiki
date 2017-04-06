## Miten pääsen alkuun?

1. Asenna [Node.js](https://nodejs.org/en/)
2. Ota ensiaskeleet Reactiin [täällä](https://facebook.github.io/react/docs/hello-world.html). 
3. Tutustu [Create React App](https://github.com/facebookincubator/create-react-app) generaattoriin ja asenna se. Jos olet kokenut kehäkettu, niin voit myös lähteä tyhjästä (avainsanat Googletusta varten ovat mm. "Webpack" ja "Babel"). Webpackiin ja Babeliin kannattaa tutustua pintapuolisesti vaikka käyttäisikin Create React Appia.
4. Tee aluksi jotain pientä Reactin kanssa ja ala sen jälkeen miettimään, mikä rooli Reactilla voisi olla omassa projektissasi.
5. Tee ensimmäinen testi, joka testaa mitä tahansa (katso alempaa vinkkejä testaamiseen). Kannattaa myös kokeilla [Travista](https://travis-ci.org/) tässä vaiheessa.
6. Julkaise sovelluksesi esim. [GitHub pagesissa](https://pages.github.com/) kautta.
   * Helpointa on luoda tätä varten oma repositorio `GITHUB_KÄYTTÄJÄTUNNUS.github.io` ja lisätä se remoteksi projektiisi suorittamalla `git remote add production https://github.com/GITHUB_KÄYTTÄJÄTUNNUS/GITHUB_KÄYTTÄJÄTUNNUS.github.io.git`.
   * Voit nyt pushata haluamasi muutokset GitHub Pagesiin suorittamalla `git push production master`. Muutokset tulisi tulla voimaan pian osoitteeseen `https://GITHUB_KÄYTTÄJÄNNUS.github.io`.

## Homma hallussa! Mitä seuraavaksi?

Riippuu täysin projektissa, Googlettamalla löytyy vaikka mitä JavaScript maailmasta. Jos etsit valmiita kirjastoja, [npm](https://www.npmjs.com/) on paikka josta kannattaa etsiä. Tässä kuitenkin lista kirjastoja, manuaaleja ja työkaluja, joista voi olla hyötyä (:exclamation:= erityisen hyödyllinen).

* Sovelluksen tilanhallinta: [Redux](http://redux.js.org/)❗️ 
* Testaaminen: [Ava](https://github.com/avajs/ava), tai [Jest](https://facebook.github.io/jest/) testien suoritusympäristönä ja React komponenttien testaamiseen [Enzyme](https://github.com/airbnb/enzyme). Selaimen DOM-renderöinnin ja muiden ominaisuuksien simuloimiseen kannattaa käyttää [jsdom](https://github.com/tmpvar/jsdom):ia [browser-env](https://github.com/lukechilds/browser-env):in kanssa. Kun joudut luomaa stubeja, mockeja, spyita, niin [Sinon](http://sinonjs.org/) on hyvä valinta❗️   
* Hyvän koodin kirjoittaminen: [Airbnb React/JSX Style Guide](https://github.com/airbnb/javascript/tree/master/react)❗️
* Tiedon tallennus: [Firebase](https://firebase.google.com/) tai selaimen natiivi [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) ([Dexie](http://dexie.org/) on hyvä abkstraktio)❗️
* Mahtavia React resursseja: [Awesome React](https://github.com/enaqx/awesome-react)
* Nätit käyttöliittymät: [reactstrap](https://reactstrap.github.io/) ja [React Toolbox](http://react-toolbox.com/#/) 