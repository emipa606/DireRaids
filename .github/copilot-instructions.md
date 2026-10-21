# Copilot Instructions for Dire Raids (Continued) Mod Development

This document serves as a guide for using GitHub Copilot in developing and maintaining the Dire Raids (Continued) mod for RimWorld. It provides an overview, key features, coding patterns, integration tips, and Harmony patching practices to ensure smooth development and consistent coding standards.

## Mod Overview and Purpose

**Mod Name:** Dire Raids (Continued)

**Description:**
Dire Raids (Continued) enhances RimWorld by introducing a new mid-to-late game event known as a "Dire Raid." This event, like standard raids, occurs infrequently but with greater intensity, posing a significant threat to well-established colonies. The objective is to add excitement and challenge to the late game, preventing a sense of complacency once a colony is well developed.

**Primary Purpose:**
- Introduce the "Dire Raid" event that scales difficulty by increasing raid strength points.
- Provide players with customizable options to adjust the frequency and intensity of Dire Raids.

## Key Features and Systems

- **Dire Raid Event:** 
  - Occurs less frequently than regular raids.
  - Triggers only when colonies have reached a certain size and development stage.
  - Can modify the intensity of raids introduced by other mods, if compatible.

- **Customizable Settings:**
  - Players can adjust difficulty and occurrence settings via the in-game Mod Settings menu.
  - Supported settings include adjustments to the Danger Multiplier which influences the difficulty scaling.

- **Multi-Language Support:**
  - Currently supports translations in English, French, German, Chinese, Korean, Japanese, Polish, Portuguese, Russian, and Spanish.
  
- **Performance Considerations:**
  - Cleanup utility suggestions like RuntimeGC for handling lag from large numbers of pawns.

## Coding Patterns and Conventions

- **Naming Conventions:**
  - Classes and methods are named using PascalCase.
  - Private fields and variables are named using camelCase with prefix underscores if necessary.
  
- **File Organization:**
  - Separate concerns by splitting code into specific files: `DireRaids.cs`, `DireRaidsMod.cs`, `DireRaidsSettings.cs`, and `IncidentWorker_DireRaidEnemy.cs`.

- **Modding Guidelines:**
  - Adhere to RimWorld's modding practices to ensure compatibility and stability.
  - Make sure XML definitions are well-structured and adhere to XML standards.

## XML Integration

- **XML Files:**
  - The `About.xml` file contains metadata about the mod, dependencies, and authorship.
  - The `RaidStrategies.xml` file is used to define specific raid strategies available to Dire Raids.
  - Ensure XML files correctly reference dependencies like UnlimitedHugs.HugsLib to avoid runtime errors.

## Harmony Patching

- **Using Harmony:**
  - Utilize Harmony to safely patch game methods and inject custom behavior where necessary.
  - Ensure patches are conditional and verified to prevent unintended side effects.
  - Leverage `HarmonyMethod` attributes to target specific methods for modification or extension.

## Suggestions for Copilot

- **Assist with Code Completion:**
  - Leverage Copilot for generating code snippets, especially for boilerplate code in C# and XML.
  - Use Copilot to suggest method names, variable names, and class structures as per the conventions outlined above.

- **Optimize Patch Implementations:**
  - Implement Harmony patches by prompting Copilot for typical use cases such as method prefixing or postfixing.
  - Utilize Copilot's suggestions to streamline logic within methods like `ResolveRaidPoints` and `GetLetterText`.

- **Documentation:**
  - Use Copilot to generate comments and documentation for methods, making the codebase more readable and maintainable.

For additional support and error reporting, refer to the project's community resources and communication channels as outlined in the FAQ section.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

