This app builds with `java` and used `javaFX` to make GUIs. It connects to database used `JBDC`.

![](https://github.com/betty2310/FOMATEM/blob/main/assets/illu.png)

# Workflow

Workflow if you want to use this app to select expected footballer.

```
Query -> Overview -> Detail
```

# Project structure

```bash
├──  src
│  ├──  main
│  │  ├──  java
│  │  │  ├──  com
│  │  │  │  ├──  betty2310
│  │  │  │  │  ├──  app
│  │  │  │  │  │  ├──  connection
│  │  │  │  │  │  │  └──  Database.java
│  │  │  │  │  │  ├──  model
│  │  │  │  │  │  │  ├──  ClubOverviewTable.java
│  │  │  │  │  │  │  ├──  CoachOverviewTable.java
│  │  │  │  │  │  │  ├──  FootballerOverviewTable.java
│  │  │  │  │  │  │  └──  LogTable.java
│  │  │  │  │  │  ├──  ClubDetail.java
│  │  │  │  │  │  ├──  ClubOverview.java
│  │  │  │  │  │  ├──  ClubPane.java
│  │  │  │  │  │  ├──  CoachOverview.java
│  │  │  │  │  │  ├──  CoachPane.java
│  │  │  │  │  │  ├──  FootballerDetail.java
│  │  │  │  │  │  ├──  FootballerOverview.java
│  │  │  │  │  │  ├──  FootballerPane.java
│  │  │  │  │  │  ├──  LandingPage.java
│  │  │  │  │  │  ├──  Log.java
│  │  │  │  │  │  ├──  Login.java
│  │  │  │  │  │  └──  Main.java
│  │  │  └──  module-info.java
│  │  ├──  resources
│  │  │  ├──  META-INF
│  │  │  │  └──  MANIFEST.MF
│  │  │  └──  com
│  │  │     └──  betty2310
│  │  │        ├──  app
│  │  │        │  ├──  icon
│  │  │        │  ├──  ClubDetail.fxml
│  │  │        │  ├──  ClubOverview.fxml
│  │  │        │  ├──  ClubPane.fxml
│  │  │        │  ├──  CoachOverview.fxml
│  │  │        │  ├──  CoachPane.fxml
│  │  │        │  ├──  FootballerDetail.fxml
│  │  │        │  ├──  FootballerOverview.fxml
│  │  │        │  ├──  FootballerPane.fxml
│  │  │        │  ├──  LandingPage.fxml
│  │  │        │  ├──  Log.fxml
│  │  │        │  ├──  Login.fxml
│  │  │        │  └──  style.css
```