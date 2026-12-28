# Architecture

Everything happens on the phone. There is no account and no server.

```mermaid
flowchart LR
  subgraph app["Expo app, React Native"]
    home["Home<br/>grid of photos"]
    add["Add contact"]
    edit["Edit contact"]
    people["Contact list<br/>constants/Person.ts"]
  end

  store[("AsyncStorage<br/>on the phone")]
  gallery["Photo gallery"]
  dialer["Phone dialer"]

  home --> add
  home --> edit
  gallery -->|image picker| add
  add --> people
  edit --> people
  home <--> people
  people <--> store
  home -->|tel: link| dialer
```

## Main decisions

- One tap to call. The call button on each photo opens a tel: link, so the
  phone's own dialer makes the call.
- Works offline. Contacts are saved on the device as JSON.
- Demo contacts. The first time it opens, the app shows sample contacts.
  Their photos are the only thing it loads from the internet.
