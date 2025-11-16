# CLAUDE.md - Baseball Number Guessing Game

## Project Overview

**Baseball** is an Android mobile application that implements a number-guessing puzzle game with baseball-themed scoring mechanics. Players attempt to guess a 3-digit number, receiving feedback in the form of "strikes" (correct digit in correct position) and "balls" (correct digit in wrong position).

- **Package Name**: `noh.seung.hwa.baseball`
- **Version**: 1.0.6 (versionCode 106)
- **Language**: Java
- **Min SDK**: 15 (Android 4.0.3)
- **Target SDK**: 26 (Android 8.0)
- **Supported Languages**: English, Korean (한국어), Japanese (日本語), Spanish (Español), Chinese (中文)

---

## Tech Stack

### Core Technologies
- **Language**: Java
- **Platform**: Android SDK 26
- **Build System**: Gradle 2.3.3
- **IDE**: Android Studio

### Key Dependencies
```gradle
- com.android.support:appcompat-v7:26.+
- com.android.support.constraint:constraint-layout:1.0.2
- com.android.support:support-v4:26.+
- com.google.firebase:firebase-core:10.0.1
- com.google.firebase:firebase-crash:10.0.1
- com.google.firebase:firebase-ads:10.0.1
```

### Services
- **Firebase**: Analytics and crash reporting
- **Google AdMob**: Monetization through banner ads
- **AdMob Publisher ID**: `ca-app-pub-3056892491225323`

---

## Project Structure

```
/home/user/Baseball/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/noh/seung/hwa/baseball/
│   │   │   │   ├── BaseballActivity.java         # Main Activity (entry point)
│   │   │   │   ├── classes/
│   │   │   │   │   ├── Guess.java                # Game logic engine
│   │   │   │   │   ├── Element.java              # Data model for guesses
│   │   │   │   │   └── ElementAdapter.java       # ListView adapter
│   │   │   │   └── testers/
│   │   │   │       └── TestMain.java             # Console testing utility
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   │   ├── activity_baseball.xml     # Main UI layout
│   │   │   │   │   └── element_list.xml          # List item layout
│   │   │   │   ├── mipmap-*/                     # App icons (all densities)
│   │   │   │   ├── drawable-*/                   # Images (all densities)
│   │   │   │   ├── values/strings.xml            # Default strings (English)
│   │   │   │   ├── values-en/strings.xml         # English
│   │   │   │   ├── values-ko/strings.xml         # Korean
│   │   │   │   ├── values-ja/strings.xml         # Japanese
│   │   │   │   ├── values-es/strings.xml         # Spanish
│   │   │   │   ├── values-zh/strings.xml         # Chinese
│   │   │   │   ├── values/colors.xml             # Color palette
│   │   │   │   └── values/styles.xml             # Theme definitions
│   │   │   └── AndroidManifest.xml
│   │   ├── test/                                 # Unit tests (JVM)
│   │   └── androidTest/                          # Instrumented tests
│   ├── build.gradle                              # App-level config
│   └── proguard-rules.pro
├── build.gradle                                  # Project-level config
├── settings.gradle
├── gradle.properties
├── gradlew / gradlew.bat                         # Gradle wrapper
└── [Image assets and APK files]
```

---

## Key Components

### 1. BaseballActivity.java
**Location**: `app/src/main/java/noh/seung/hwa/baseball/BaseballActivity.java`

**Purpose**: Main Activity - handles all UI interactions, game flow, and AdMob integration

**Key Responsibilities**:
- Initialize Firebase and Google Mobile Ads
- Handle number pad input (buttons 0-9)
- Validate and submit player guesses
- Display game results (strikes/balls)
- Manage game reset functionality
- Maintain guess history in ListView

**Important Methods**:
- `onCreate()`: Initializes UI components, Firebase, and starts new game
- `onClick()`: Handles all button click events
- `gameStart()`: Resets game state and generates new random number
- `setDigits()`: Processes number pad input
- `valueJudge()`: Validates and evaluates player's guess
- `miaDisplay()`: Shows hints about the answer (after correct guess)
- `yourInitialize()`: Clears player input display
- `elementInitialize()`: Clears guess history

**UI Components**:
- 3 TextViews for answer display (mLeftMia, mCenterMia, mRightMia)
- 3 TextViews for player input (mLeftYours, mCenterYours, mRightYours)
- 10 number buttons (0-9)
- Send button and Reset button
- ListView for guess history
- AdView for banner ads

### 2. Guess.java
**Location**: `app/src/main/java/noh/seung/hwa/baseball/classes/Guess.java`

**Purpose**: Core game logic - random number generation and strike/ball calculation

**Key Responsibilities**:
- Generate random 3-digit number with unique digits (0-9)
- Calculate strikes and balls for each guess
- Validate input format
- Format judgment results as strings

**Important Methods**:
- `setRandomString()`: Generates the secret number
- `judge()`: Evaluates a guess and returns strike/ball count
- `setNumbers()`: Parses player input
- `getBallStrike()`: Formats result as "X s, Y b" string
- `getRandomString()`: Returns the secret number (for reveal)

**Game Rules Implementation**:
- **Strike**: Correct digit in correct position
- **Ball**: Correct digit in wrong position
- **Win Condition**: 3 strikes (all digits correct)

### 3. Element.java
**Location**: `app/src/main/java/noh/seung/hwa/baseball/classes/Element.java`

**Purpose**: Data model representing a single guess and its result

**Properties**:
- `number`: Player's guess (3-digit string)
- `result`: Judgment result (e.g., "2 s, 1 b" or "Success!")

### 4. ElementAdapter.java
**Location**: `app/src/main/java/noh/seung/hwa/baseball/classes/ElementAdapter.java`

**Purpose**: Custom ArrayAdapter for displaying guess history in ListView

**Layout**: Uses `element_list.xml` to show guess + result in each row

---

## Development Workflows

### Building the Project

```bash
# Clean build
./gradlew clean

# Build debug APK
./gradlew assembleDebug

# Build release APK
./gradlew assembleRelease

# Install debug build on connected device
./gradlew installDebug

# Install and launch
./gradlew installDebug && adb shell am start -n noh.seung.hwa.baseball/.BaseballActivity
```

### Running Tests

```bash
# Run unit tests (JVM)
./gradlew test

# Run instrumented tests (requires device/emulator)
./gradlew connectedAndroidTest

# Run all tests
./gradlew check
```

### Key Build Configurations

**Release Build**:
- ProGuard: **DISABLED** (minifyEnabled false)
- Signing: Uses keystore in `/key/` directory
- ProGuard rules: `proguard-rules.pro` (configured but not active)

**Debug Build**:
- Debuggable: true
- Default configuration

---

## Coding Conventions

### Java Code Style
- **Package naming**: lowercase, dot-separated (e.g., `noh.seung.hwa.baseball.classes`)
- **Class naming**: PascalCase (e.g., `BaseballActivity`, `ElementAdapter`)
- **Variable naming**: camelCase with 'm' prefix for instance variables (e.g., `mGuess`, `mLeftMia`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `TAG`)
- **findViewById pattern**: Traditional (not using view binding)
- **Event handling**: Implements `View.OnClickListener` with `switch` statement in `onClick()`

### Resource Naming Conventions
- **IDs**: snake_case (e.g., `send_button`, `lnumber_mia`)
- **Layouts**: lowercase with underscores (e.g., `activity_baseball.xml`, `element_list.xml`)
- **Strings**: snake_case (e.g., `app_name`, `restart_title`)
- **Colors**: camelCase (e.g., `colorPrimary`, `colorAccent`)

### Android Patterns Used
- Single Activity architecture (no fragments)
- AlertDialog.Builder for confirmations
- ArrayList + Custom ArrayAdapter for list views
- Toast messages for user feedback
- Portrait-only orientation (`android:screenOrientation="portrait"`)

---

## Internationalization (i18n)

### Supported Languages
The app supports 6 language variants through Android's resource qualification system:

| Language | Resource Folder | Example Translation |
|----------|----------------|---------------------|
| English (default) | `values/` | "Numeric puzzle" |
| English | `values-en/` | "Numeric puzzle" |
| Korean | `values-ko/` | "숫자 맞추기" |
| Japanese | `values-ja/` | "数字パズル" |
| Spanish | `values-es/` | "Rompecabezas numérico" |
| Chinese | `values-zh/` | "数字拼图" |

### String Resources Structure
All localized strings are defined in `strings.xml` files:
- **19 string resources** per language
- **Key resources**: `app_name`, `send`, `restart`, `correct_number`, `confirm`, `cancel`
- **Non-translatable**: `banner_ad_unit_id` (AdMob configuration)

### Adding New Translations
When adding or modifying UI strings:

1. **Update all language files** in parallel:
   ```
   app/src/main/res/values/strings.xml       (default)
   app/src/main/res/values-en/strings.xml    (English)
   app/src/main/res/values-ko/strings.xml    (Korean)
   app/src/main/res/values-ja/strings.xml    (Japanese)
   app/src/main/res/values-es/strings.xml    (Spanish)
   app/src/main/res/values-zh/strings.xml    (Chinese)
   ```

2. **Always use string resources** in layouts and Java code:
   ```java
   // Good
   getString(R.string.app_name)

   // Bad
   "Numeric puzzle"  // Hard-coded string
   ```

3. **Test syntax** after changes (recent commits show localization fixes)

4. **Mark non-translatable strings**:
   ```xml
   <string name="banner_ad_unit_id" translatable="false">ca-app-pub-...</string>
   ```

---

## Common Tasks for AI Assistants

### Adding a New Feature

1. **Analyze existing patterns** in `BaseballActivity.java`
2. **Update UI** in `res/layout/activity_baseball.xml`
3. **Add string resources** to ALL 6 language files
4. **Implement logic** following existing naming conventions
5. **Test on multiple language settings**

### Fixing Bugs

1. **Check recent commits** for context (e.g., localization fixes)
2. **Read relevant class** (Guess.java for logic, BaseballActivity.java for UI)
3. **Reproduce issue** by understanding game flow
4. **Apply fix** maintaining code style
5. **Test on physical device or emulator**

### Updating Dependencies

1. **Edit** `app/build.gradle`
2. **Sync Gradle** files: `./gradlew --refresh-dependencies`
3. **Test thoroughly** - Firebase and AdMob require specific versions
4. **Check for breaking changes** in Android Support Library updates

### Adding Localization

1. **Create new values folder**: `res/values-XX/` (XX = language code)
2. **Copy** `values/strings.xml` as template
3. **Translate all 19 strings**
4. **Verify XML syntax** (use recent commits as reference)
5. **Test** by changing device language settings

### Modifying Game Logic

1. **Edit** `Guess.java` for core algorithm changes
2. **Update** `BaseballActivity.java` if UI interaction changes
3. **Test with** `TestMain.java` console utility first
4. **Add proper validation** for edge cases
5. **Update string resources** if messages change

### Working with Layouts

1. **Edit** `activity_baseball.xml` for main screen
2. **Edit** `element_list.xml` for list item appearance
3. **Use ConstraintLayout** for main activity (modern approach)
4. **Test on multiple screen sizes** (mdpi, hdpi, xhdpi, xxhdpi, xxxhdpi)
5. **Maintain portrait orientation** constraint

---

## Build & Deploy

### Release Checklist

1. **Update version** in `app/build.gradle`:
   ```gradle
   versionCode 107      // Increment
   versionName "1.0.7"  // Update
   ```

2. **Configure signing** (keystore in `/key/` directory)

3. **Build release APK**:
   ```bash
   ./gradlew assembleRelease
   ```

4. **Locate APK**: `app/build/outputs/apk/release/app-release.apk`

5. **Test on real device** before publishing

6. **Upload to Google Play Console**

### ProGuard Configuration

Currently **DISABLED** in release builds:
```gradle
minifyEnabled false
```

To enable obfuscation:
1. Set `minifyEnabled true` in `app/build.gradle`
2. Review `proguard-rules.pro`
3. Add rules for Firebase/AdMob if needed
4. Test thoroughly to avoid runtime crashes

---

## Testing

### Test Structure

**Unit Tests** (Local JVM):
- Location: `app/src/test/java/noh/seung/hwa/baseball/`
- Framework: JUnit 4.12
- Current coverage: **Minimal** (example test only)

**Instrumented Tests** (Android):
- Location: `app/src/androidTest/java/noh/seung/hwa/baseball/`
- Framework: Espresso 2.2.2 + AndroidJUnit4
- Current coverage: **Minimal** (package name verification only)

### Testing Recommendations for AI Assistants

When adding features or fixing bugs, **create proper tests**:

1. **Unit test game logic**:
   ```java
   // Test Guess.java
   @Test
   public void testStrikeBallCalculation() {
       Guess guess = new Guess();
       guess.setRandomString("123");
       String result = guess.judge("124");
       assertEquals("1 s, 1 b", result);
   }
   ```

2. **Espresso UI tests** for critical flows:
   ```java
   @Test
   public void testNumberInput() {
       onView(withId(R.id.button_1)).perform(click());
       onView(withId(R.id.lnumber_yours)).check(matches(withText("1")));
   }
   ```

3. **Console testing** with `TestMain.java`:
   - Quick validation of game logic
   - No Android environment needed
   - Located in `testers/` package

### Running Tests

```bash
# Unit tests only
./gradlew test

# Instrumented tests (device required)
./gradlew connectedAndroidTest

# All tests
./gradlew check

# Specific test class
./gradlew test --tests noh.seung.hwa.baseball.ExampleUnitTest
```

---

## Important Notes & Gotchas

### 1. Firebase Configuration
- **AdMob Publisher ID** is hardcoded in `BaseballActivity.onCreate()`: `ca-app-pub-3056892491225323~5931025059`
- **Banner Ad Unit ID** is in non-translatable strings
- **Firebase SDK versions must match** - currently using 10.0.1 across all modules

### 2. Git Workflow
- **Current branch**: `claude/claude-md-mi13tqt3uxoiod6q-017SwznYbQtDKDycRrwBVD4q`
- **All changes must be committed** to this branch
- **Push with**: `git push -u origin <branch-name>`
- **Branch naming**: Must start with `claude/` and end with session ID

### 3. Localization Pitfalls
- Recent commits show **localization syntax errors** - validate XML carefully
- **All 6 language files must be updated** together
- Missing translations fall back to `values/strings.xml` (English)
- Use Android Studio's Translation Editor for consistency

### 4. Android Version Compatibility
- **Min SDK 15** means supporting Android 4.0.3+ (very old devices)
- **Target SDK 26** is Android 8.0 (outdated - consider updating)
- **Support Library 26.+** uses `+` wildcard - consider pinning versions

### 5. Resource Management
- **Images exist in 5 densities** - maintain consistency when adding new graphics
- **App icon**: `@mipmap/baseball_icon` (custom, not default launcher icon)
- **Hardcoded layout dimensions** - test on tablets and large phones

### 6. Code Patterns to Follow

**findViewById Pattern** (traditional, pre-ViewBinding):
```java
mLeftMia = (TextView) findViewById(R.id.lnumber_mia);
findViewById(R.id.send_button).setOnClickListener(this);
```

**Click Handling** (single listener, switch statement):
```java
@Override
public void onClick(View view) {
    switch (view.getId()) {
        case R.id.button_0:
            // Handle button 0
            break;
        case R.id.send_button:
            // Handle send
            break;
    }
}
```

**String Resources** (always use R.string):
```java
Toast.makeText(this, R.string.confirm_toast, Toast.LENGTH_SHORT).show();
```

### 7. ProGuard is Disabled
- Release builds currently **do not obfuscate** code
- APK size could be reduced with ProGuard/R8
- If enabling, test thoroughly - Firebase/AdMob may need keep rules

### 8. Ad Integration
- **AdMob loads on app start** in `onCreate()`
- **Banner ad is in layout** XML (`activity_baseball.xml`)
- **Test ads vs production ads** - use test device IDs during development

### 9. Screen Orientation
- **Portrait only** - locked in AndroidManifest
- Landscape mode is **not supported**
- UI layout assumes vertical orientation

### 10. Build Performance
- **Gradle JVM args**: `-Xmx1536m` (defined in `gradle.properties`)
- **Build tools**: 26.0.1
- **Compilation may be slow** on older machines - consider incremental builds

---

## Recent Development History

Based on recent commits:

1. **2d2a8e8** - "현지화 구문 오류 수정2" (Localization syntax error fix #2)
2. **fa73788** - "현지화 구문 오류 수정" (Localization syntax error fix)
3. **3c997df** - "국제화 작업" (Internationalization work)
4. **6cec583** - "다이얼로그 설치" (Dialog installation)
5. **968d46d** - "first commit"

**Pattern**: Recent work focused on internationalization and fixing localization issues.

---

## Quick Reference for AI Assistants

### File Locations Cheat Sheet

| What | Where |
|------|-------|
| Main Activity | `app/src/main/java/noh/seung/hwa/baseball/BaseballActivity.java` |
| Game Logic | `app/src/main/java/noh/seung/hwa/baseball/classes/Guess.java` |
| UI Layout | `app/src/main/res/layout/activity_baseball.xml` |
| English Strings | `app/src/main/res/values/strings.xml` |
| Korean Strings | `app/src/main/res/values-ko/strings.xml` |
| App Icon | `app/src/main/res/mipmap-*/baseball_icon.png` |
| Build Config | `app/build.gradle` |
| Manifest | `app/src/main/AndroidManifest.xml` |

### Common Commands

```bash
# Build
./gradlew assembleDebug
./gradlew assembleRelease

# Install
./gradlew installDebug

# Test
./gradlew test                    # Unit tests
./gradlew connectedAndroidTest    # Instrumented tests

# Clean
./gradlew clean

# View dependencies
./gradlew app:dependencies

# Gradle sync
./gradlew --refresh-dependencies
```

### Key Resource IDs

**Activity Layout** (`activity_baseball.xml`):
- Number display (answer): `lnumber_mia`, `cnumber_mia`, `rnumber_mia`
- Number display (player): `lnumber_yours`, `cnumber_yours`, `rnumber_yours`
- Buttons: `button_0` through `button_9`, `send_button`, `start_button`
- List: `list_view`
- Ad: `adView`

### String Resource Keys
- `app_name` - App title
- `send` - Submit button text
- `restart` - Reset button text
- `correct_number` - Success message
- `confirm_toast` - Validation message
- `restart_title` / `restart_message` - Dialog texts
- `confirm` / `cancel` - Dialog buttons

---

## Questions or Issues?

When working on this codebase:

1. **Check this CLAUDE.md first** for patterns and conventions
2. **Review recent commits** for context on changes
3. **Test on actual Android device/emulator** when possible
4. **Update all 6 language files** when changing strings
5. **Follow existing code style** (mPrefix, switch statements, etc.)
6. **Commit with clear messages** in English or Korean
7. **Push to the correct branch** (starts with `claude/`)

**Remember**: This is a production app with real users. Maintain quality, test thoroughly, and preserve the existing architecture unless explicitly asked to refactor.

---

**Last Updated**: 2025-11-16 (Auto-generated based on repository analysis)
**Claude Assistant**: Use this document as your primary reference for understanding and working with the Baseball codebase.
