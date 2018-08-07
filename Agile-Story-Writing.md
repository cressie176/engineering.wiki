A good story is an invitation to a conversation, not a replacement for one. Stories should be short. It is rare for a 2 day story to take 4, but it is not uncommon for a 5 day story to take 10. They should deliver business value. 

### Story Title
The story title should be punchy and meaningful. Where possible it should be written with a non technical audience in mind, e.g.

```
Automatically invite new staff to the company portal
```

It's fashionable for stories to use the following formula...

```
I as a portal administrator would like to invite new staff to the company portal automatically 
so that I can save time
```

This is an anti-pattern. Such stories are dull and uninspiring. The authors often resort to a generic user and benefit. Worst of all when displayed on an electronic board may be truncated. I've seen Jira boards with 300 stories titled "I as a user would like...". They only had the story number to differentiate them.

A better alternative to the "I as a user" anti-pattern is to use [personas]. A good persona helps us identify with types of users (although some argue personas are misleading since users are always individuals), and if well written will tell us what behaviour we should aim to change.

```
Peter: Automatically invite new staff to the company portal
```

### Story Context
The "so that" part of the "I as a user" anti-pattern is valuable.  It provides context. Without context the developers are less likely to spot incorrect assumptions or inconsistencies. Attempting to squeeze the benefits of a story into a single sentence is often unrealistic. Instead record it in the story content

```
So that:

    (a) Staff no longer need to submit an access request 
    (b) Staff can access portal without delay
    (c) I can spend my time on more important things
```

The story content may include background that will contribute towards the context.

### Acceptance Criteria
Acceptance criteria should ideally reflect requirements, not a solution, e.g.

- [ ] New staff are automatically invited to the portal
- [ ] Staff are not invited the portal if
    - [ ] they have a pending invitation
    - [ ] they previously accepted an invitation
    - [ ] they previously rejected an invitation
    - [ ] they were previously removed from the portal by an administrator

I say **ideally**, because some members of a mixed ability team may need help designing a solution. A well functioning agile project would solve this through pairing, but this is not always practical if the team is distributed and working across timezones. Regrettably the engineers with the experience to design a solution are not always available. Therefore including a complete or partial solution may be necessary.







