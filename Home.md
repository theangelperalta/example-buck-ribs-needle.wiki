# RIBs, Needles, and Plugins
RIBs is Uber's cross-platform architecture [framework](https://github.com/uber/RIBs/wiki). Needle is a dependency injection (DI) [framework](https://github.com/uber/needle) for Swift. The purpose of this project is show how these to frameworks and the concept of [Plugins](https://eng.uber.com/plugins/) can come together to make cohesive and robust app architecture.
## Hierarchy
This project's hierarchy and structure differs slightly from the RIB's example project, [Tic Tac Toe](https://github.com/uber/RIBs/wiki/iOS-Tutorial-2), in that this project includes a `Configuration`, `Logged In Plugin Point`, and `ScoreSheet` components.
<p align="center">
<img src="https://github.com/Angel-Cortez/example-buck-ribs-needle/raw/master/Docs/Buck-RIBs-NeedleV1.0.0.png" width=500 alt="RIBs"/>
</p>

## Configuration
`Configuration` is a component, where app configuration code is retreived for app use. This configuration code may hold important metadata and state information of the app and it's plugins. For example, in this project we load metadata necessay for the UI of the `ScoreSheet` plugin, such as the `displayName` and `enabled` (which is enables or disables the `ScoreSheet` plugin). 

**PLEASE NOTE**: In this project, the app does not launch into main flow without receiving configuration code; however this is [anti-pattern](https://en.wikipedia.org/wiki/Anti-pattern#Software_engineering) for retrieving remote configuration code. Please refer to the following [blog post](https://firebase.google.com/docs/remote-config/loading), in which the Firebase team provides guidelines on retrieving and loading remote configuration.
## Logged In Plugin Point
`Logged In Plugin Point` is a component, where `Logged In` plugins integrate. However, unlike at [Uber](https://eng.uber.com/plugins/) (_Enforcing isolation between parent RIBs and children_), we haven't used custom build tooling to ensure parent RIBs cannot refer to child RIB. In this project, we enforce separation of concerns using a separate modules. One module for the integration point [LoggedInPluginPoint](https://github.com/Angel-Cortez/example-buck-ribs-needle/blob/master/Libraries/LoggedInPluginPoint/Sources/Core/LoggedInNonCoreComponent.swift), and another for the which contains the Plugin protocol abstraction, [LoggedInPlugin](https://github.com/Angel-Cortez/example-buck-ribs-needle/blob/master/Libraries/LoggedInPlugin/Sources/Core/ILoggedInPlugin.swift). Finally, integrating in the [Logged In](https://github.com/Angel-Cortez/example-buck-ribs-needle/blob/master/App/Sources/LoggedIn/LoggedInComponent.swift) component.


## ScoreSheet