 # Dating Web App — Design & Feature Specification

## 1. Product concept
Create a welcoming, mobile-first dating app prototype that helps adults discover compatible people and start conversations. The first version is a client-side demo built with HTML, CSS, JavaScript, Bootstrap, and `localStorage`—not a production service.

## 2. Design direction
- **Visual style:** warm, optimistic, clean; soft coral/rose accent, deep plum text, neutral backgrounds, rounded cards, generous spacing.
- **Layout:** Bootstrap responsive grid and components. Desktop uses a compact top navigation and centered content; mobile uses a simplified header and bottom navigation.
- **Primary screens:** Welcome/onboarding, profile setup, Discover, Likes, Matches, Chat, and Settings.
- **Discover card:** photo or placeholder, first name, age, city, short bio, interests, and clear Like / Pass controls.
- **Feedback:** toast for actions, empty states with next steps, loading/skeleton treatment if sample data is delayed, and confirmation before destructive actions.

## 3. Core features
1. **Onboarding:** collect display name, age confirmation (18+), location label, bio, interests, and partner preferences. Allow skipping optional fields.
2. **Profile editor:** update personal details and preferences; validate required fields and sensible lengths.
3. **Discovery:** browse seeded demo profiles, filter by age range and shared interests, and exclude the current user, passed profiles, and existing matches.
4. **Like / pass:** store decisions locally. A mutual like creates a match. Provide undo only for the most recent action in the demo.
5. **Matches:** list mutual matches, show match date and a link to conversation; allow unmatching with confirmation.
6. **Messaging demo:** text-only conversation per match, timestamps, character limit, and local persistence. Clearly label that messages are stored only in this browser.
7. **Safety controls:** report/block actions in the interface; blocked profiles disappear from discovery and matches. Demo reports are local records, not sent to a moderation team.
8. **Settings:** edit profile/preferences, reset demo data, and explain local storage and privacy limitations.

## 4. Suggested structure
```text
index.html       Semantic page sections and Bootstrap component markup
styles.css       Theme tokens, custom layout, responsive refinements
app.js           State, rendering, validation, and event handlers
```
Use Bootstrap via a pinned CDN version or local dependency. Keep custom CSS small and use vanilla JavaScript; avoid introducing a backend requirement.

## 5. Client-side data model
Use versioned, namespaced keys and parse storage defensively:
```js
{
	version: 1,
	profile: { id, name, age, city, bio, interests: [], preferences: { minAge, maxAge } },
	decisions: [{ profileId, type: "like" | "pass", at }],
	matches: [{ id, profileId, matchedAt, blocked: false }],
	conversations: { [matchId]: [{ id, text, sentAt }] },
	reports: [{ profileId, reason, createdAt }]
}
```
Seed a small set of fictional profiles on first run. Store only non-sensitive demo data. Handle unavailable, malformed, or quota-exceeded `localStorage` gracefully, and provide a reset action. Do not store passwords, identity documents, precise location, or other sensitive data.

## 6. Implementation plan
1. Build semantic HTML shell and responsive Bootstrap navigation.
2. Define CSS theme variables and reusable profile-card, badge, and empty-state styles.
3. Add sample data, storage helpers, schema versioning, and safe initialization.
4. Implement onboarding/profile editing and validation.
5. Implement discovery filters, decisions, mutual-match logic, and match list.
6. Add local chat, block/report controls, settings, and reset flow.
7. Test on narrow and wide screens, keyboard-only navigation, empty/malformed storage, and browser refresh persistence.

## 7. Quality and acceptance criteria
- No horizontal overflow at mobile widths; controls have comfortable touch targets.
- All actions work with keyboard and have visible focus states; form inputs have labels and errors are announced accessibly.
- Age is validated as 18 or older; all sample people and photos are fictional or appropriately licensed.
- Data survives refresh in the same browser and can be cleared from Settings.
- Filtering and action state remain consistent after refresh; a mutual like produces one match only.
- Include a visible prototype/privacy notice: local data is browser-specific, can be erased, and is not secure or synced.

## 8. Out of scope for this prototype
Real accounts/authentication, server-side storage, cross-device sync, payments, geolocation, push notifications, real-time chat, identity verification, and actual report moderation. These require a secure backend and operational privacy/safety processes before launch.
