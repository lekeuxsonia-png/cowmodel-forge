# Custom Cow Model (Forge 1.20.1)

Build the jar (needs JDK 17 + Gradle 8.1.1, or the wrapper from any Forge 1.20.1 MDK):

    gradle build          # jar ends up in build/libs/cowmodel-1.20.1-1.0.0.jar

No install? Push this folder to a GitHub repo: the included Action builds the jar
(Actions tab -> latest run -> Artifacts -> cowmodel-jar).

Test in dev: `gradle runClient`. Drop the jar in `mods/` with Forge 47.x for 1.20.1.

Tweak size: re-run the converter with a different S in the export script, or scale in CowCustomModel.renderToBuffer.
