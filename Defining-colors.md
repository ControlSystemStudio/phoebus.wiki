# Handling colors in Phoebus


## Intro

As of this writing, color handling in Phoebus is incoherent. An app may set
colors through Java setters, inline styles, FXML attributes, stylesheets, or the
DisplayBuilder's color service, and these often override each other. The aim of
this proposal is to define a better approach.


## Open questions

These are listed up front to make it clear which parts of the text below are not
final.

- Design is preliminary.
- What to do when colors are generated? An example is colors used for the plot
  traces.
- Is it feasible to let the user override colors that are not explicitly listed in the default theme pack, but come from the default JavaFX theme? Perhaps using only `.def` files is too limiting, and it would make sense to allow having a CSS file as part of the theme pack.
- The reqs say that all colors used in DisplayBuilder have to be accessible through the `.def` file. Does that mean that the JavaFX widgets that are used to implement DisplayBuilder widgets need simpler styling, completely separate from styling of main window widgets?


## Requirements

1. All colors used in Phoebus are named and defined in a single user-accessible
   place. This includes all colors used explicitly, as well as those used
   implicitly by JavaFX. However, the latter are treated as second-class: the
   user may override them, but Phoebus cannot provide any guidance.

   Rationale: All colors need to be configurable by users without patching and
   rebuilding Phoebus apps. However, there are many colors that Phoebus leaves
   at JavaFX defaults. Figuring out their roles and finding proper names for
   these colors is a difficult and never-ending task that Phoebus developers
   cannot take on. However, it makes sense to provide a mechanism that user can
   use to experiment.

1. There are two kinds of colors:

   1. Colors of the Phoebus panels, dialogs, and icons.
   2. Colors of DisplayBuilder.

   The two kinds of look colors are completely separate and do not affect each
   other. If visual consistency between Phoebus panels and displays is desired,
   it is up to the users to ensure the colors match.

   Rationale: There clearly are colors that should be shared between Phoebus
   apps and displays so that they are always the same. Example: alarm status.
   However, _which_ colors should be shared is surely a contentious topic. Thus,
   it is better to give the users a mechanism to specify colors, and leave the
   ~~bikeshedding~~policy to them.

1. Colors used by Phoebus are named according to their roles. When a role is the
   same in several Phoebus apps and DisplayBulder, the name is the same.

   Rationale: This is a corollary to the previous requirement. The user should
   be able to easily match the "major alarm" role in DisplayBuilder to the one
   in the Alarm Tree.

1. Colors can be aliases for other colors.

   Rationale: This reduces copy-pasting when aiming for visual consistency.
   Because colors are named after their roles, the result shouldn't be too
   confusing. For example, checkbox background can be defined to be the same as
   the button background.

1. The user can define additional colors that are not needed by Phoebus. A
   namespace (e.g. a prefix) is provided that will never be used by Phoebus
   color roles.

   Rationale: Users need to be able to add colors that do not correspond to
   roles. It is useful to have a color named "green" that is a specific shade of
   green and can be used whenever you need green, regardless of the role. As a
   corollary to the previous requirement, it allows to define a consistent set
   of theme colors, and then using them in different roles.

1. All DisplayBuilder colors are named and configurable. Colors of a widget in
   Phoebus apps are separate from colors of a similar widget in DisplayBuilder.

   Rationale: At the time of writing, it is not possible to e.g. change the
   color of a button or checkbox using a `colors.def` file. That's related to
   the fact that it makes little sense to expose every single color involved in
   drawing a widget as a property in DisplayBuilder, or expose all of the colors
   used for widgets in the DisplayBuilder color picker. However, that doesn't
   mean that they can't be confiurable through configuration files.

1. Colors for displays can be tagged to appear in the DisplayBuilder color
   picker.

   Rationale: Exposing the myriad colors involved in drawing displays in the
   color picker would be overwhelming. Only a limited set are relevant for
   creating control screens. However, deciding which ones these are has huge
   bikeshedding potential, so it should be configurable.

1. Icons are configurable.

   Rationale: Substantially changing colors of Phoebus toolbars requires a
   matching set of icons.


## How colors are defined

One possible approach is introducing a "theme pack", for the lack of a better
term. It is a directory containing color definition files and icons. In the
future, it could be extended with font definition files.

To make things simple, Phoebus does not use any colors that are not in a theme
pack, and comes with a theme pack that sets all the defaults. The built-in pack
is used even if the user points the configuration to a different theme. The
colors and icons in the user-provided pack override those in the default pack,
and those that are absent in the user-provided pack remain at their defaults.

Color definitions are given in the format of the existing `colors.def` file,
which is much simpler than stylesheets and already supports colors referring to
other colors.

Directory structure of a theme pack:

- `default-theme/`
  * `icons/`
    + `core/`
      - `up.png`
      - `home.png`
      - …
    + `scan/`
      - `up.png`
      - `scan_plot.png`
      - …
  * `base.def`
  * `alarm.def`
  * `olog.def`
  * …
  * `displaybuilder.def`
  * `colors.def`

Icons are grouped by application.

Colors are also grouped by application, one file per application. However, there
is a `base.def` file that contains definitions of color roles inherited by all
applications. This allows the per-app files to only specify color roles specific
to that application.

Note the use of term _color role_ instead of color. Colors are named according
to their roles. It makes sense to define a separate role for, e.g., the
background of a panel in an app, even if the default value is the color of the
base background.

The `displaybuilder.def` file contains roles that pertains to displays, and in
the default theme pack, this is _all_ the colors that appear in a display. The
`colors.def` file also pertains to the display, but the colors defined here also
appear in the DisplayBuilder color picker.

Each color (role) name may only appear once across all files. The order of
definitions is _not_ important, i.e., a color can refer to another color that is
defined later in the same file or in a different file altogether. This makes it
easier to write these files, and to override a default color in a user-specified
theme pack because you can be sure that a name is unique.


## How to get there (roadmap)

TODO
