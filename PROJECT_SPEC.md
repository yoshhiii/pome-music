# Pome Music Initial Project Spec

## Goal

Build a Linux desktop proof of concept for an Apple Music client using Tauri. The first milestone is not a polished music app; it is to prove that Apple Music authentication, catalog search, and full protected track playback work reliably inside a Tauri/WebKitGTK app on Pop!_OS/Ubuntu.

The app should be designed as provider-aware from the start, so future services such as YouTube Music or Spotify can be explored without rewriting the UI and playback state model. Only Apple Music will be implemented during the POC.

## Target Platform

- Primary: Pop!_OS/Ubuntu Linux.
- Secondary: other mainstream Linux distros where Tauri/WebKitGTK dependencies are available.
- Cross-platform support is not required for the POC.

## Technology Choices

- Desktop shell: Tauri 2.
- Frontend: React, TypeScript, Vite.
- Backend: minimal Rust/Tauri backend only where required.
- Apple integration: MusicKit on the Web plus Apple Music API.
- Dev token generation: Node/TypeScript script using local Apple key material.

React is preferred over Svelte for the POC because the main risk is MusicKit/WebKitGTK compatibility, not frontend size or UI complexity. Using familiar frontend tooling keeps the experiment focused.

## POC Success Criteria

The POC is successful if all of the following work in both dev mode and a packaged Tauri app:

- MusicKit JS loads successfully.
- A pasted developer token configures MusicKit.
- The user can authorize Apple Music.
- A music user token is obtained for the session.
- Catalog song search works through the Apple Music API.
- Selecting a song starts full Apple Music playback, not only a preview.
- Basic controls work: play, pause, next, previous.
- Playback state and errors are visible enough to diagnose failures.

## Non-Goals

- No polished visual design.
- No playlist editing.
- No recommendations.
- No library sync.
- No lyrics.
- No offline playback or downloads.
- No lossless, Dolby Atmos, or advanced audio features.
- No hosted token service.
- No persistent credential storage.
- No additional music providers implemented during the POC.

## Apple Music Integration

Apple Music requires two token concepts:

- Developer token: identifies the app to Apple. It is a JWT signed with Apple Developer key material. It is required to configure MusicKit and call Apple Music API endpoints.
- Music user token: represents the signed-in Apple Music user. It is obtained through MusicKit authorization and is required for user-specific APIs and playback authorization.

The POC will not bundle Apple private key material into the desktop app. The developer token will be generated outside the app and pasted into the POC UI.

## Apple Developer Setup Documentation

The project should include documentation for:

- Apple Developer Program requirement.
- Creating the MusicKit/media identifier and private key.
- Locating required values:
  - Team ID.
  - Key ID.
  - `.p8` private key file.
- Generating a local developer token.
- Keeping private keys outside the repository.

## Token Generator

Provide a Node/TypeScript dev script that:

- Reads `APPLE_TEAM_ID`.
- Reads `APPLE_KEY_ID`.
- Reads `APPLE_PRIVATE_KEY_PATH`.
- Optionally reads `APPLE_TOKEN_TTL_DAYS`.
- Signs an ES256 JWT for Apple Music.
- Prints the developer token to stdout.

The script is for local development only. A production app should use a hosted token service or another secure token delivery mechanism.

## Provider-Aware Design

The app should be designed around generic music concepts while keeping provider-specific behavior isolated.

Initial provider ID:

```ts
type ProviderId = "apple-music";
```

Future provider IDs may include:

```ts
type ProviderId = "apple-music" | "youtube-music" | "spotify" | "local-files";
```

Generic domain model:

```ts
type Track = {
  provider: ProviderId;
  id: string;
  title: string;
  artists: Artist[];
  album?: Album;
  artworkUrl?: string;
  durationMs?: number;
};

type Artist = {
  id?: string;
  name: string;
};

type Album = {
  id?: string;
  title: string;
  artworkUrl?: string;
};
```

Provider capabilities should be explicit instead of assuming every provider supports every feature:

```ts
type ProviderCapabilities = {
  catalogSearch: boolean;
  libraryRead: boolean;
  playlistRead: boolean;
  playlistWrite: boolean;
  fullPlayback: boolean;
  lyrics: boolean;
  recommendations: boolean;
};
```

Initial provider interface:

```ts
type MusicProvider = {
  id: ProviderId;
  name: string;
  capabilities: ProviderCapabilities;
  searchTracks(query: string, options?: SearchOptions): Promise<Track[]>;
  player: PlayerProvider;
};

type PlayerProvider = {
  playTrack(track: Track): Promise<void>;
  pause(): Promise<void>;
  resume(): Promise<void>;
  next(): Promise<void>;
  previous(): Promise<void>;
  getState(): Promise<PlayerState>;
};
```

This is an adapter boundary, not a plugin system. The POC should not add dynamic provider loading, plugin marketplaces, or complex dependency injection.

## Proposed Source Structure

```txt
src/
  app/
    App.tsx
  providers/
    types.ts
    appleMusic/
      appleMusicApi.ts
      appleMusicProvider.ts
      musicKit.ts
  playback/
    playbackState.ts
  styles/
    app.css
docs/
  apple-music-token.md
scripts/
  generate-apple-music-token.ts
```

## POC UI

The first UI should be a single page with diagnostic panels.

### MusicKit Status

Show:

- Script loaded status.
- MusicKit global availability.
- Configured status.
- Last error.

### Developer Token

Show:

- Textarea for pasted developer token.
- Configure MusicKit button.
- Configuration result.

The developer token should be kept in memory only.

### Authorization

Show:

- Authorize Apple Music button.
- Unauthorize/reset button.
- Whether a music user token exists.
- Authorization errors.

Do not display the full music user token.

### Search And Playback

Show:

- Storefront input defaulting to `us`.
- Search input.
- Song results with title, artist, album, artwork, and provider ID.
- Click-to-play behavior.
- Controls for play, pause, next, previous.
- Current playback state.
- Current item metadata if available.
- Last playback error.

## Apple Music API Search

Initial search should call:

```txt
GET https://api.music.apple.com/v1/catalog/{storefront}/search?term={query}&types=songs&limit=10
```

Required header:

```txt
Authorization: Bearer <developer-token>
```

User-specific APIs are out of scope for the initial POC.

## Tauri Security And CSP

Start with minimal Tauri permissions. Add network/CSP allowances only as needed for:

- Apple MusicKit CDN.
- Apple Music API.
- Apple authentication and MusicKit domains required by authorization/playback.

Avoid broad wildcard CSP rules except temporarily while diagnosing a specific failure.

## Linux Dependency Notes

Document Ubuntu/Pop!_OS setup for:

- Node.js LTS.
- Rust stable.
- Tauri Linux build dependencies.
- WebKitGTK dependencies.
- Build essentials.

If playback fails, investigate whether additional GStreamer/media packages are required before declaring Tauri non-viable.

## Validation Plan

Run the following checks in order:

1. Launch dev app.
2. Load MusicKit JS.
3. Paste generated developer token.
4. Configure MusicKit.
5. Authorize Apple Music.
6. Search for a song.
7. Click a result and attempt full playback.
8. Test play, pause, next, and previous.
9. Build packaged Tauri app.
10. Repeat auth, search, and playback in packaged app.

## Decision Matrix

| Result | Decision |
| --- | --- |
| Auth, search, and full playback work in dev and packaged app | Continue with Tauri |
| Auth and search work, but full playback fails | Run an Electron spike with the same provider interface |
| MusicKit fails to load or configure | Investigate CSP and WebKit compatibility |
| Auth popup or navigation fails | Investigate Tauri webview navigation/window handling |
| Packaged app fails but dev works | Fix Tauri CSP/assets/runtime configuration |
| Only previews play | Tauri is likely not viable for a real Apple Music client |

## Future Provider Notes

YouTube Music and similar services should be treated as separate provider spikes after Apple Music playback is proven or rejected.

Important risks for YouTube Music:

- No stable official public YouTube Music API comparable to Apple Music API.
- Many clients rely on unofficial reverse-engineered APIs.
- Playback may require an embedded web player.
- Terms and API stability need review before serious implementation.

The current POC should preserve enough abstraction to avoid a rewrite, but it should not solve multi-service playback yet.
