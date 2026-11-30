# Answers – TP 1, TP 2, TP 3

## TP 1

Q1. node_modules/ is in .gitignore, so it is not sent to GitHub.
Whoever clones the project runs npm install to rebuild it from package.json.

Q2. \_layout.tsx is the root layout (navigation setup for all screens).
index.tsx is the home screen (route "/").

Q3. Text strings must be rendered within a <Text> component.
Rule: all text must be inside a <Text>.

Q4. keyExtractor gives each item a unique key so React can track the rows.
Two items with the same id cause a warning, and rows can be duplicated or mixed up.

Q5. The counter goes from 3 to 4 items reported.
Both fields are emptied by setTitle('') and setPlace('') in addItem().

Q6. push changes the same array, so React sees no change and does not re-render.
setItems([newItem, ...items]) creates a new array, which makes React update the screen.

Q7. The screen shows "0 items reported" and "Nothing reported yet."
It tells the user the app works and the list is simply empty, instead of a blank screen.

Q8. The browser stretches the app over a wide window, while the emulator is phone-sized.
Inputs also get a focus outline in the browser.

Final questions

1. A prop is passed from a parent and is read-only; a state belongs to the component and re-renders it when it changes.
2. React Native has no HTML: text is drawn by a native text component, and <View> is only a container.
3. FlatList renders only the visible rows (fast) and builds the cards automatically from the data.

---

## TP 2

Q1. Property 'claimed' is missing in type '{ id; title; place }' but required in type 'Item'.
Item now requires claimed, and the old starter objects don't have it.

Q2. "3 items reported · 2 still waiting for their owner" and "Running on android".
The word comes from Platform.OS.

Q3. Both screens use the same state through useItems() (held in ItemsProvider).
When addItem updates it, the home screen re-renders with the new item.

Q4. From the id in the URL (/item/[id]), read with the hook useLocalSearchParams.

Q5. The card becomes faded with a "✓ Claimed" badge, and the "still waiting" number goes down by 1.
On an iPhone, the same code shows the native iOS switch.

Q6. The browser shows "This item does not exist (anymore)."
The confirmation dialog does not appear in the browser (Alert only works on device/emulator).

Exercise 8 – navigation map
From the home screen, pressing "+ Report an item" opens the Add screen, which uses addItem; pressing Save adds the item and goes back to the home screen.
Tapping a card opens the Item screen, which uses toggleClaimed and removeItem; removing an item (or pressing back) returns to the home screen, which reads items.

Final questions

1. State inside index.tsx is local to it; a context above all screens lets every screen share the data.
2. The brackets mark a dynamic route: it matches /item/anything, and the value is available as id.
3. It removes the top screen from the stack and goes back to the previous one.

---

## TP 3

Q1. Copy the three versions from your package.json (they match your Expo SDK).
Note: the package is @react-native-async-storage/async-storage; the sheet's "asyncstorage" is a typo.

Q2. Without the check, the empty list is saved at startup and can overwrite the stored items.
The items would then disappear after a reload.

Q3. result.canceled is true, and no photo is returned.

Q4. The camera accesses a sensor, so the user must give consent first.
The gallery picker is a system screen where the user chooses, so the app only gets that one file.

Q5. The first number is the latitude, the second is the longitude.
Write yours here (example: 37.42200, -122.08400).

Q6. The share sheet offers apps that accept text (messaging, email, copy...).
Without a location, latitude is undefined, so the check item.latitude !== undefined hides the map link.

Q7. The app shows the alert "Location access was refused." instead of crashing.
It is handled by the check "if (status !== 'granted')" with an Alert and a return in useMyLocation().

Final questions

1. npx expo install picks versions compatible with your Expo SDK; npm install takes the latest, which may not match.
2. Camera and location are private data, so the system forces the app to ask and lets the user refuse.
3. Push notifications/background tasks, and native integration (share sheet, opening the maps app).
