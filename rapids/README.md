# Rapids Mobile Wallet

**Contributor** · [RapidsOfficial/Rapids-mob-IOS-Android](https://github.com/RapidsOfficial/Rapids-mob-IOS-Android)

Rapids network's mobile wallet app for iOS and Android — open source, MIT licensed.

---

## About the project

A React Native (ejected) mobile wallet application with a clear, conventional architecture:

- **React Native** (ejected, to allow native-code dependencies)
- **Redux** for state management, with **Redux Persist** for state persistence
- **Redux Saga** to separate side effects and async logic from UI/state
- **React Navigation**, wrapped in a dedicated `NavigationService` for routing outside of component context
- **reduxsauce** to reduce Redux boilerplate
- **axios** for API calls
- ESLint/Prettier preconfigured for consistent code style

### Directory layout

```
App/
├── Components/    # presentational components
├── Containers/    # screens (container components)
├── Config/        # app configuration
├── Navigators/     # React Navigation navigators
├── Sagas/         # Redux sagas
├── Services/      # API clients & app services
├── Stores/        # Redux actions, reducers, stores
├── Theme/         # base styles
└── Assets/        # images, audio, etc.
```

## My contribution

_[Add specifics here — e.g. which features, screens, or fixes you worked on, and any PRs worth linking directly]_

## Tech Stack

`React Native` · `Redux` · `Redux Saga` · `Redux Persist` · `React Navigation` · `axios`

---

<p align="center"><i>Full source: <a href="https://github.com/RapidsOfficial/Rapids-mob-IOS-Android">github.com/RapidsOfficial/Rapids-mob-IOS-Android</a></i></p>
