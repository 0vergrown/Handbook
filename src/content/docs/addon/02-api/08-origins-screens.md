---
title: Origins Screens
description: "Adding your own choose and view screens to Origins, building on the classic and grid screens, and adding widgets to them without mixins."
---

Origins opens its choose and view screens through `OriginScreens`, a registry of screen factories in `dev.overgrown.origins.client.screen`. A mod can add its own layouts there, and players pick one in the Origins config, the same way they pick between the classic and grid screens. The API is the same on Fabric 1.20.1, Fabric 1.21.1 and NeoForge 1.21.1.

Everything on this page is client code. Keep it in classes that only the client loads, and behind an Origins check if Origins is an optional dependency (see [Depending on Origins](/docs/addon/api/origins-api#depending-on-origins)).

## Registering a screen

```java
import dev.overgrown.origins.client.screen.OriginScreens;

OriginScreens.registerChoose(
    ResourceLocation.fromNamespaceAndPath("example", "list"),
    Component.translatable("example.screen.list"),
    ListChooseScreen::new);

OriginScreens.registerView(
    ResourceLocation.fromNamespaceAndPath("example", "codex"),
    Component.translatable("example.screen.codex"),
    CodexViewScreen::new);
```

Register from your client entrypoint: a `ClientModInitializer` on Fabric, or `FMLClientSetupEvent` on NeoForge. On 1.20.1, build the ID with `new ResourceLocation("example", "list")`.

The ID is what a player puts in the `selection_screen` or `view_screen` [setting](/docs/datapack/origins/custom-gui#player-settings), and the name is what the config screen shows. The config screens on both loaders cycle through every registered screen, so yours is listed there with no extra work. Registering an ID that is already taken replaces the older factory and logs a line saying so.

| Method | What it does |
| --- | --- |
| `registerChoose(id, name, factory)` | Adds a choose screen. The factory gets an `OriginSelection` and returns a `Screen`. |
| `registerView(id, name, factory)` | Adds a view screen. The factory takes no arguments. |
| `chooseScreens()`, `viewScreens()` | The registered IDs, in the order they were registered. |
| `chooseName(id)`, `viewName(id)` | The name a screen was registered with. |
| `activeChoose()`, `activeView()` | The ID the player's settings point at, or `CLASSIC` when no registered screen has that ID. |
| `choose(selection)`, `view()` | Builds the active screen without opening it. |
| `openChoose(selection)`, `openView()` | Builds the active screen and opens it. |
| `isChoosing(screen)` | Whether a screen is part of choosing an origin, meaning it implements `ChoosingScreen`. |

`OriginScreens.CLASSIC` (`origins:classic`) is registered for both kinds, and `OriginScreens.GRID` (`origins:grid`) for choosing only.

Origins calls `openChoose` whenever the server asks a player to pick an origin, which covers the first join, an Orb of Origin and `/origin gui`. It calls `openView` when the player presses the view key. If your factory throws or returns null, Origins logs the error and opens the classic screen instead, so a broken layout never leaves a player unable to choose.

## The selection

An `OriginSelection` holds everything a choose screen needs for one layer: the origins the player can pick, in display order, the random pick if the layer offers one, the title, and the call that sends the choice.

| Method | Returns |
| --- | --- |
| `layer()` | The layer being chosen. |
| `origins()` | The choosable origins this player can take, sorted by impact and then `order`. |
| `size()`, `get(index)`, `isEmpty()` | The origins and the random pick as one list, with the random pick last. |
| `allowsRandom()`, `random()` | Whether the layer offers a random pick, and the placeholder `Origin` that stands for it. |
| `isRandom(origin)` | Whether an origin is that placeholder. |
| `randomNames()` | The names a random pick can land on, for the window to list. |
| `title()` | The title from the layer's `gui_title`, or the default one. |
| `choose(origin)` | Sends the pick to the server and hands over to the next layer. |
| `layers()`, `layerIndex()`, `fromOrb()`, `dirtBackground()` | Where the choice came from, and what the next layer's screen needs. |

`choose` is the only call that changes anything. It sends the pick, the random placeholder included, and replaces your screen with Origins' waiting screen. When the server answers with the next layer, that layer's screen opens through `openChoose` again, so your layout stays in use for every layer. `OriginSelection.DEFAULT_ORDER` is the comparator behind the order of `origins()`.

## A choose screen of your own

`OriginDisplayScreen` draws the origin window: background, name plate, impact dots, description, powers, badges and scroll bar, all from the textures that [custom GUIs](/docs/datapack/origins/custom-gui) resolve. Extend it and add your own way of picking:

```java
import dev.overgrown.origins.client.screen.ChoosingScreen;
import dev.overgrown.origins.client.screen.OriginDisplayScreen;
import dev.overgrown.origins.client.screen.OriginSelection;
import dev.overgrown.origins.origin.Origin;
import net.minecraft.client.gui.components.Button;
import net.minecraft.network.chat.Component;

public class ListChooseScreen extends OriginDisplayScreen implements ChoosingScreen {

    private final OriginSelection selection;
    private Origin shown;

    public ListChooseScreen(OriginSelection selection) {
        super(Component.translatable("origins.screen.choose_origin"), selection.dirtBackground());
        this.selection = selection;
        if (!selection.isEmpty()) show(selection.get(0));
    }

    private void show(Origin origin) {
        shown = origin;
        boolean random = selection.isRandom(origin);
        if (random) setRandomOriginText(selection.randomNames());
        showOrigin(origin, selection.layer(), random);
    }

    @Override
    protected void init() {
        super.init();
        guiLeft = this.width - windowWidth - 20;
        for (int i = 0; i < selection.size(); i++) {
            Origin origin = selection.get(i);
            addRenderableWidget(Button.builder(origin.name(), b -> show(origin))
                .bounds(20, 20 + i * 22, 120, 20).build());
        }
        addRenderableWidget(Button.builder(Component.translatable("origins.gui.select"), b -> {
            if (shown != null) selection.choose(shown);
        }).bounds(guiLeft + windowWidth / 2 - 50, guiTop + windowHeight + 5, 100, 20).build());
    }

    @Override
    public boolean shouldCloseOnEsc() {
        return false;
    }

    @Override
    protected Component getTitleText() {
        return selection.title();
    }
}
```

This lists the layer as a column of buttons on the left, shows the clicked origin in the usual window on the right, and sends the pick with Select. Escape stays disabled, as on the built-in choose screens, since a player who closes the screen is left without an origin.

### Hooks on the display screen

| Member | Use |
| --- | --- |
| `guiLeft`, `guiTop` | The top left corner of the window. `init()` centres it, and a subclass can move it after calling `super.init()`. |
| `windowWidth`, `windowHeight` | The window's size, 176 by 182. |
| `showOrigin(origin, layer, random)` | Puts an origin in the window and resolves its textures. |
| `setRandomOriginText(names)` | The names listed while the random placeholder is on show. |
| `getCurrentOrigin()`, `getCurrentLayer()` | What the window shows. |
| `textures()` | The resolved `OriginGuiTextures` for the origin on show. |
| `renderOriginWindow(graphics, mouseX, mouseY)` | Draws the whole window by calling the hooks below. |
| `blitWindowBackground(graphics)`, `blitWindowBorder(graphics)` | The background and the border. |
| `renderOriginHeader(graphics)` | The name plate, the icon and the name. |
| `renderImpactDots(graphics, mouseX, mouseY)` | The impact dots and their tooltip. |
| `renderOriginContent(graphics, mouseX, mouseY)` | The description, powers and badges, with scrolling applied. |
| `renderScrollbar(graphics, mouseX, mouseY)` | The scroll bar. |
| `getTitleText()` | The title drawn above the window. |

## Building on the built-in screens

`ChooseOriginScreen` (classic) and `ChooseOriginGridScreen` (grid) are open classes, so a layout that only changes a few things can extend one and register itself under a new ID.

| Screen | Hooks |
| --- | --- |
| `ChooseOriginScreen` | `selection()`, `selectedIndex()` and `select(index)`, which moves the arrows' position and shows that entry. |
| `ChooseOriginGridScreen` | `selection()`, `shown()`, `entries()` (the filtered and sorted list), `show(origin)`, `matches(origin)` (the search filter) and `query()` (the search text, trimmed and in lower case), `pages()`, `fitsGrid()`, `initGrid()`, `initArrows()`, `renderPanel(...)`, `gridTextures()`, `panelLeft` and `panelTop`, the layout constants `PANEL_WIDTH`, `PANEL_HEIGHT`, `PANEL_GAP`, `SLOT_SIZE`, `COLUMNS`, `ROWS` and `PER_PAGE`, and the inner widgets `OriginSlot` and `SortButton`. |

```java
import dev.overgrown.origins.client.screen.ChooseOriginGridScreen;
import dev.overgrown.origins.client.screen.OriginSelection;
import dev.overgrown.origins.origin.Origin;
import java.util.Locale;

public class DeepSearchGridScreen extends ChooseOriginGridScreen {

    public DeepSearchGridScreen(OriginSelection selection) {
        super(selection);
    }

    @Override
    protected boolean matches(Origin origin) {
        return super.matches(origin)
            || origin.description().getString().toLowerCase(Locale.ROOT).contains(query());
    }
}
```

Registered with `OriginScreens.registerChoose(id, name, DeepSearchGridScreen::new)`, this grid also finds origins by words in their description.

> [!NOTE]
> The grid builds its list in its constructor, before a subclass has set its own fields. An override of `matches` can't rely on fields of your subclass, so read what it needs from the screen, as `query()` does here.

## Adding widgets without a subclass

To add a button to a screen that stays the player's choice, use the loader's own screen events instead of a mixin. They fire after `init()`, so the layout fields are already set.

```java
import dev.overgrown.origins.client.screen.ChooseOriginGridScreen;
import net.fabricmc.fabric.api.client.screen.v1.ScreenEvents;
import net.fabricmc.fabric.api.client.screen.v1.Screens;

ScreenEvents.AFTER_INIT.register((client, screen, width, height) -> {
    if (!(screen instanceof ChooseOriginGridScreen)) return;
    Screens.getButtons(screen).add(Button.builder(Component.literal("?"),
            b -> Util.getPlatform().openUri("https://example.com/origins"))
        .bounds(width - 24, 4, 20, 20).build());
});
```

On NeoForge the same button goes in through `ScreenEvent.Init.Post`:

```java
@EventBusSubscriber(modid = "example", value = Dist.CLIENT)
public final class ExampleScreenEvents {

    @SubscribeEvent
    public static void onScreenInit(ScreenEvent.Init.Post event) {
        if (!(event.getScreen() instanceof ChooseOriginGridScreen)) return;
        event.addListener(Button.builder(Component.literal("?"),
                b -> Util.getPlatform().openUri("https://example.com/origins"))
            .bounds(event.getScreen().width - 24, 4, 20, 20).build());
    }
}
```

Check for `OriginDisplayScreen` instead to reach every screen that draws the origin window, or for `ViewOriginScreen` to reach only the classic view screen.

## Marker interfaces

Two small interfaces tell Origins what a screen is for.

| Interface | Implement it on | What Origins does with it |
| --- | --- | --- |
| `ChoosingScreen` | A choose screen | `OriginScreens.isChoosing` reports it, and Origins closes it when the server says every layer is chosen. |
| `RefreshableScreen` | A view screen | Origins calls `refresh()` when the player's swaps or swap pool change while it is open. The view key also does nothing while one is open, so it never opens a second copy on top. |

A view screen built on `OriginDisplayScreen` can follow `ViewOriginScreen`: list the player's layers with [`OriginView`](/docs/addon/api/origins-api#what-origin-does-this-player-have), call `showOrigin` for the one on show, and rebuild in `refresh()`.
