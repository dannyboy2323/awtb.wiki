[**Postcard Stories — API Docs**](../../../README.md)

***

[Postcard Stories — API Docs](../../../README.md) / [lib/analytics](../README.md) / analyticsEvents

# Variable: analyticsEvents

> `const` **analyticsEvents**: `object`

Defined in: [lib/analytics.ts:7](https://github.com/dannyboy2323/awtb/blob/d76f17427bcbf57e76f33049a61d35a9c3e1c953/lib/analytics.ts#L7)

Stable semantic event names used by the browser analytics boundary.

Keep names in past tense and never include user-provided data in the event
name. Dynamic context belongs in PostHog's event properties.

## Type Declaration

### contentAnchorOpened

> `readonly` **contentAnchorOpened**: `"content_anchor_opened"` = `'content_anchor_opened'`

### draftModeDisabled

> `readonly` **draftModeDisabled**: `"draft_mode_disabled"` = `'draft_mode_disabled'`

### footerAboutOpened

> `readonly` **footerAboutOpened**: `"footer_about_opened"` = `'footer_about_opened'`

### headerAboutOpened

> `readonly` **headerAboutOpened**: `"header_about_opened"` = `'header_about_opened'`

### headerHomeOpened

> `readonly` **headerHomeOpened**: `"header_home_opened"` = `'header_home_opened'`

### lightboxClosed

> `readonly` **lightboxClosed**: `"story_lightbox_closed"` = `'story_lightbox_closed'`

### panelOpened

> `readonly` **panelOpened**: `"story_panel_opened"` = `'story_panel_opened'`

### portableLinkOpened

> `readonly` **portableLinkOpened**: `"portable_link_opened"` = `'portable_link_opened'`

### sanityCorsManagementOpened

> `readonly` **sanityCorsManagementOpened**: `"sanity_cors_management_opened"` = `'sanity_cors_management_opened'`

### storyOpened

> `readonly` **storyOpened**: `"story_opened"` = `'story_opened'`
