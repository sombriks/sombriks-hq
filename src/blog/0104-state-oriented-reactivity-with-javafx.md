---
layout: blog-layout.pug
date: 2026-12-09
tags:
  - posts
  - reactivity
  - javafx
  - jbang
  - java
  - unirest
  - test
  - junit
  - testfx
draft: false
---
# STate-Oriented REactivity with JavaFX Samples

I propose we call this technique **STORE**.

## Reactivity on the rise

Unlike the _event-stream based reactivity_, this one is much easier to use and
maintain. And in such times like these where code generation is more accessible
than ever, make it easier to debug matters not only for you, but for your AI
minion too.

## Let's get real code this time

Since in the [previous article](/blog/0103-ten-reacrtive-design-patterns/) we
discussed some techniques, this time we will put them into practice.

With [JavaFX](https://openjfx.io/).

## Simple event ingress, atomic and derived state

The classic hello world in reactivity is the button counter. Ir was there in
the [AngularJS](https://angular.io/) page in 2012.

A didactic counter in JavaFX can be done like this. First the FXML template:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?import javafx.scene.control.Button?>
<fx:root xmlns="http://javafx.com/javafx"
         xmlns:fx="http://javafx.com/fxml/1"
         stylesheets="@/styles/app.css"
         type="hello.examples.Counter">
    <Button fx:id="btn" text="Counter: 0" onAction="#increment"/>
</fx:root>
```

Then the implementation:

```java
package hello.examples;

import hello.FxmlComponent;
import javafx.beans.binding.Bindings;
import javafx.beans.property.IntegerProperty;
import javafx.beans.property.SimpleIntegerProperty;
import javafx.fxml.FXML;
import javafx.scene.control.Button;
import javafx.scene.layout.StackPane;

/**
 * simplest event ingress and atomic state
 */
public class Counter extends StackPane implements FxmlComponent {

    private final IntegerProperty count = new SimpleIntegerProperty(0);

    @FXML
    private Button btn;

    public Counter() {
        loadTemplate();
    }

    @FXML
    private void increment() {
        count.set(count.get() + 1);
    }

    @FXML
    private void initialize() {
        btn.textProperty().bind(Bindings.concat("Counter: ", count));
    }
}
```

In this sample we can clearly see the event ingress and the derived state: we
ingest the click event, which changes our state. Then the chance triggers all
derived states to recalculate, and then we get our label updated.

In JavaFX, derived states are called _bindings_.

## Shallow / Deep state

For complex state graphs, there are many ways to wire that, but the idiom
widely used in JavaFX is POJO models with properties inside. For example, one
could represent the `login model` like this:

```java
package hello.examples.models;

import hello.examples.dtos.Login;
import javafx.beans.binding.Bindings;
import javafx.beans.binding.BooleanBinding;
import javafx.beans.binding.ObjectBinding;

/**
 * 'deep' state on javafx via model definition
 */
public class LoginModel {

    private final EmailProperty email = new EmailProperty();
    private final PasswordProperty password = new PasswordProperty();

    private final BooleanBinding valid = email.validBinding().and(password.validBinding());
    private final ObjectBinding<Login> login = Bindings.createObjectBinding(() -> {
        if (email.isEmpty().or(password.isEmpty()).get()) return null;
        return new Login(email.get(), password.get());
    }, email, password);

    public EmailProperty getEmail() {
        return email;
    }

    public PasswordProperty getPassword() {
        return password;
    }

    public ObjectBinding<Login> getLogin() {
        return login;
    }

    public BooleanBinding validBinding() {
        return valid;
    }

    public void reset() {
        email.set(null);
        password.set(null);
    }
}

```

And it can be consumed in the _controller_:

```java
package hello.examples;

import hello.FxmlComponent;
import hello.examples.controls.FieldEmail;
import hello.examples.controls.FieldPassword;
import hello.examples.dtos.Login;
import hello.examples.models.LoginModel;
import javafx.fxml.FXML;
import javafx.scene.control.Alert;
import javafx.scene.control.Button;
import javafx.scene.layout.StackPane;

/**
 * deep state sample. Do it with property models
 */
public class LoginForm extends StackPane implements FxmlComponent {
    public LoginForm() {
        loadTemplate();
    }

    private final LoginModel model = new LoginModel();

    @FXML
    private FieldEmail fieldEmail;

    @FXML
    private FieldPassword fieldPassword;

    @FXML
    private Button bLogin;

    @FXML
    private void cancel() {
        model.reset();
    }

    @FXML
    private void login() {
        Login login = model.getLogin().get();
        Alert alert = new Alert(Alert.AlertType.INFORMATION);
        alert.setTitle("Login");
        alert.setHeaderText("Login successful!");
        alert.setContentText(login.toString());
        alert.showAndWait();
        model.reset();
    }

    @FXML
    private void initialize() {
        model.getEmail().feedbackBinding(fieldEmail.emailProperty());
        model.getPassword().feedbackBinding(fieldPassword.passwordProperty());
        bLogin.disableProperty().bind(model.validBinding().not());
    }

}
```

You can _declare_ most of what you need instead of actively _push_ behaviors to
get the desired output. A `FieldPassword` backed by a `PasswordProperty`
guarantees that the visual aspect of the field will reflect the current state
and the property takes care of the actual value consistency. Therefore the
`bLogin.disableProperty().bind(model.validBinding().not());` is enough to be
sure about the state consistency.

## Remote reactive state and debounced state

Another cool technique is the proper use of remove resources.

In the reactive world, [Angular resource/rxResource][angular-resource] is a
neat example of this.

[angular-resource]: https://angular.dev/guide/signals/resource

The trick is to shell the remote resource using reactive properties, so when
it's processing we get one state to observe, if it failed aonther property, and
the retrieved data is another one.

The reactive capsule then can join the state graph as a first-class citizen.

For example, let's consume the [pokeapi][pokeapi] using an [unirest][unirest]
client:

[pokeapi]: https://pokeapi.co/v2
[unirest]: https://kong.github.io/unirest-java/

```java
package hello.examples.client;

import hello.examples.dtos.Pokemon;
import hello.examples.dtos.PokemonPage;
import hello.examples.dtos.PokemonResults;
import hello.examples.dtos.PokemonSpecies;
import kong.unirest.Unirest;

import java.util.Arrays;
import java.util.List;
import java.util.Map;

public enum PokeApi {
    INSTANCE;

    PokeApi() {
        Unirest.config().defaultBaseUrl("https://pokeapi.co/api/v2");
    }

    public PokemonResults listSpecies(long offset, long limit) {
        return Unirest.get("/pokemon-species")
                .queryString(Map.of("limit", limit, "offset", offset))
                .asObject(PokemonResults.class)
                .getBody();
    }

    public PokemonSpecies getSpecies(String nameOrId) {
        return Unirest.get("/pokemon-species/{nameOrId}")
                .routeParam("nameOrId", nameOrId)
                .asObject(PokemonSpecies.class)
                .getBody();
    }

    public PokemonPage listPokemons(long offset, long limit) {
        PokemonResults results = Unirest.get("/pokemon")
                .queryString(Map.of("limit", limit, "offset", offset))
                .asObject(PokemonResults.class)
                .getBody();
        List<Pokemon> pokemons = Arrays.stream(results.results()).map(result -> {
            String name = result.name();
            return getPokemon(name);
        }).toList();
        long count = results.count();
        boolean hasPrevious = results.previous() != null;
        boolean hasNext = results.next() != null;
        return new PokemonPage(count, limit, offset, hasPrevious, hasNext, pokemons);
    }

    public Pokemon getPokemon(String nameOrId) {
        return Unirest.get("/pokemon/{nameOrId}")
                .routeParam("nameOrId", nameOrId)
                .asObject(Pokemon.class)
                .getBody();
    }
}
```

This rest client can be wrapped inside a **javafx service**:

```java
package hello.examples.services;

import hello.examples.client.PokeApi;
import hello.examples.dtos.PokemonPage;
import javafx.animation.PauseTransition;
import javafx.beans.property.LongProperty;
import javafx.beans.property.SimpleLongProperty;
import javafx.concurrent.Service;
import javafx.concurrent.Task;
import javafx.util.Duration;

/**
 * debounced, remote state
 */
public class PokemonService extends Service<PokemonPage> {

    private final LongProperty offset = new SimpleLongProperty(0);
    private final LongProperty limit = new SimpleLongProperty(10);
    private final PauseTransition restartDebounce = new PauseTransition(Duration.millis(250));

    public PokemonService() {
        restartDebounce.setOnFinished(event -> restart());
        offset.addListener((observable, oldValue, newValue) -> restartDebounce.playFromStart());
        limit.addListener((observable, oldValue, newValue) -> restartDebounce.playFromStart());
    }

    public LongProperty limitProperty() {
        return limit;
    }

    public LongProperty offsetProperty() {
        return offset;
    }

    public void next() {
        offset.set(offset.get() + limit.get());
    }

    @Override
    protected Task<PokemonPage> createTask() {
        final long currentOffset = offset.get();
        final long currentLimit = limit.get();
        // this happens in another thread, so we get values here, outside
        return new Task<PokemonPage>() {
            @Override
            protected PokemonPage call() throws Exception {
                return PokeApi.INSTANCE.listPokemons(currentOffset, currentLimit);
            }
        };
    }
}
```

Thr two parameters needed to the request are our `input` properties and are
properly debounced. Then the service offers reasonable `output` states so we
can bind and listen for side effects:

```java
package hello.examples;

import hello.FxmlComponent;
import hello.examples.controls.PokemonDetails;
import hello.examples.controls.PokemonListCell;
import hello.examples.dtos.Pokemon;
import hello.examples.models.DebouncedStringProperty;
import hello.examples.services.PokemonService;
import javafx.beans.property.ObjectProperty;
import javafx.beans.property.SimpleObjectProperty;
import javafx.collections.FXCollections;
import javafx.collections.ObservableList;
import javafx.collections.transformation.FilteredList;
import javafx.fxml.FXML;
import javafx.scene.control.ListView;
import javafx.scene.control.TextField;
import javafx.scene.layout.BorderPane;
import javafx.scene.layout.StackPane;

import java.util.Locale;

public class Pokedex extends StackPane implements FxmlComponent {
    public Pokedex() {
        loadTemplate();
    }

    private final PokemonService service = new PokemonService();
    private final ObjectProperty<Pokemon> selectedPokemon = new SimpleObjectProperty<>();
    private final DebouncedStringProperty search = new DebouncedStringProperty(500);
    private final ObservableList<Pokemon> pokemons = FXCollections.observableArrayList();
    private final FilteredList<Pokemon> filteredPokemons = new FilteredList<>(pokemons, pokemon -> true);

    @FXML
    private TextField pokemonSearch;

    @FXML
    private ListView<Pokemon> pokemonList;

    @FXML
    private StackPane loadingOverlay;

    @FXML
    private BorderPane pokemonContent;

    @FXML
    private void nextPage() {
        pokemonList.getSelectionModel().clearSelection();
        service.next();
    }

    @FXML
    private void initialize() {
        // wiring states and events
        search.bind(pokemonSearch.textProperty());
        search.addListener((_, _, value) -> {
            String query = value == null ? "" : value.trim().toLowerCase(Locale.ROOT);
            filteredPokemons.setPredicate(pokemon ->
                    query.isEmpty()
                            || pokemon.name().toLowerCase(Locale.ROOT).contains(query)
                            || Long.toString(pokemon.id()).contains(query));
        });
        loadingOverlay.visibleProperty().bind(service.runningProperty());
        loadingOverlay.managedProperty().bind(loadingOverlay.visibleProperty());
        pokemonList.setCellFactory(listView -> new PokemonListCell());
        pokemonList.setItems(filteredPokemons);
        service.setOnSucceeded(event ->
                pokemons.addAll(service.getValue().pokemons()));
        pokemonList.getSelectionModel().selectedItemProperty().addListener((_, _, pokemon) ->
                selectedPokemon.set(pokemon));
        // initial state
        service.restart();
        selectedPokemon.addListener((_, _, newValue) -> {
            if (newValue != null) {
                pokemonContent.setRight(new PokemonDetails(newValue));
            } else {
                pokemonContent.setRight(null);
            }
        });
    }
}
```

## Testing

[TestFX][testfx] is a cool framework makes the hassle of UI testing bearable:

[testfx]: https://github.com/TestFX/TestFX

```java
package hello.examples.controls;

import hello.examples.models.EmailProperty;
import javafx.scene.Scene;
import javafx.scene.control.TextField;
import javafx.scene.paint.Color;
import javafx.scene.paint.LinearGradient;
import javafx.stage.Stage;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.testfx.api.FxRobot;
import org.testfx.framework.junit5.ApplicationExtension;
import org.testfx.framework.junit5.Start;

import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(ApplicationExtension.class)
class FieldEmailTest {
    private FieldEmail field;

    @Start
    private void start(Stage stage) {
        field = new FieldEmail();
        stage.setScene(new Scene(field, 300, 100));
        stage.show();
    }

    @Test
    void shouldSanitizeIllegalCharactersDirectly() {
        EmailProperty email = new EmailProperty();

        assertFalse(email.validBinding().get());
        email.set("user espa<@example.com");

        assertEquals("userespa@example.com", email.get());
        assertTrue(email.validBinding().get());

        email.set("user@");
        assertFalse(email.validBinding().get());
    }

    @Test
    void shouldShowValidationBackground(FxRobot robot) {
        robot.interact(() -> {
            TextField input = (TextField) field.lookup("#controlEmail");
            field.applyCss();
            var defaultBackground = input.getBackground();

            input.setText("invalid");
            field.applyCss();
            assertEquals(Color.web("#ffebee"), ((LinearGradient) input.getBackground().getFills().getLast().getFill()).getStops().getLast().getColor());

            input.setText("user@example.com");
            field.applyCss();
            assertEquals(Color.web("#e8f5e9"), ((LinearGradient) input.getBackground().getFills().getLast().getFill()).getStops().getLast().getColor());

            input.setText("");
            field.applyCss();
            assertEquals(defaultBackground, input.getBackground());
            assertNotEquals(Color.web("#e8f5e9"), input.getBackground().getFills().getLast().getFill());
        });
    }

    @Test
    void shouldPropagateSanitizedTextThroughBinding(FxRobot robot) {
        robot.interact(() -> {
            TextField input = (TextField) field.lookup("#controlEmail");

            input.setText("user espa<@example.com");

            assertEquals("userespa@example.com", field.emailProperty().get());
            assertEquals("userespa@example.com", input.getText());
        });
    }
}
```

And if you need to run the tests in a headless environment, a CI build for
example, TextFX supports that too. Check the [sample repo][sample-repo] for
details.

[sample-repo]: https://github.com/sombriks/hello-javafx

## So, is JavaFX any good for state-oriented reactivity?

Actually it's quite good! JavaFX features reactivity since its early versions,
the properties system is here from the beginning.

STORE (STate-Oriented REactivity. Come on people, make it a thing!) keeps being
rediscovered time to time, and now the web frameworks are moving to it under
the [Signals][signal] banner.

[signal]: https://github.com/proposal-signals/signal-polyfill

In my opinion, Combining the vast java ecosystem and modern techniques, such as
STORE, with JavaFX and low-barrier project tools like [jbang][jbang], makes
java a more than reasonable option for fast prototyping, better than  electron,
if the desktop is your main target.

[jbang]: https://jbang.dev

## Reactive state vs state machines

One question arose during this exploration: is all of this just a poorly
designed state machine?

The short answer is no.

State-based reactivity can be used to assemble state machines, but state graphs
and state machines have different concerns.

State machines prioritize transitions between states and the invariants that
determine whether a transition is valid. Their states describe mutually
exclusive modes of the machine.

Reactive state graphs can represent orthogonal states, several event input
points, and multiple side effects at once. Their primary concerns are state
propagation and derivation.

A state machine asks: "Is this transition valid given the current invariants?"
A state graph asks: "What derived state follows from this input?"

So, state machines and state-based reactivity are two distinct beasts.

## Conclusion

The [sample code][sample-repo] also contains a lot more of extra cool stuff
about JavaFX itself, although by bo means it's a complete guide on the
platform.

The STORE approach makes the code more declarative, which is by itself a big
win for maintenance and evolution.

Let's see what else can be doe from there using the state-oriented reactivity.

Happy hacking!
