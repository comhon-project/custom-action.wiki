# Customization API

This library provide a ready to use API to configure actions and there settings.

MODEL RESOLVER, CATALOGS


## Endpoints Overview

### 1. Actions

#### `GET /actions/{type}/schema`
**Description**: Retrieve the schema for a specific action type.
  
---

### 2. Manual Actions

#### `GET /manual-actions`
**Description**: Get the list of allowed manual action types.
  
#### `GET /manual-actions/{type}`
**Description**: Get details for a specific manual action type (including default settings).

#### `GET /manual-actions/{type}/scoped-settings`
**Description**: Get a list of scoped settings for a specific manual action type.

#### `POST /manual-actions/{type}/default-settings`
**Description**: Store default settings for a specific manual action type.

**Request Body**:

| Name           | Type   | Description |
|----------------|--------|-------------|
|                |        |             |

#### `POST /manual-actions/{type}/scoped-settings`
**Description**: Store scoped settings for a specific manual action type.

**Request Body**:

| Name           | Type   | Description |
|----------------|--------|-------------|
|                |        |             |

---

### 3. Default Settings

#### `GET /default-settings/{default_setting}`
**Description**: Retrieve a specific default setting.

#### `PUT /default-settings/{default_setting}`
**Description**: Update a specific default setting.

**Request Body**:

| Name           | Type   | Description |
|----------------|--------|-------------|
|                |        |             |

#### `GET /default-settings/{default_setting}/localized-settings`
**Description**: Get a list of localized settings for a specific default setting.

#### `POST /default-settings/{default_setting}/localized-settings`
**Description**: Store localized settings for a specific default setting.

**Request Body**:

| Name           | Type   | Description |
|----------------|--------|-------------|
|                |        |             |

---

### 4. Scoped Settings

#### `GET /scoped-settings/{scoped_setting}`
**Description**: Retrieve a specific scoped setting.

#### `PUT /default-settings/{default_setting}`
**Description**: Update a specific scoped setting.

**Request Body**:

| Name           | Type   | Description |
|----------------|--------|-------------|
|                |        |             |

#### `DELETE /scoped-settings/{scoped_setting}`
**Description**: Delete a specific scoped setting.

#### `GET /scoped-settings/{scoped_setting}/localized-settings`
**Description**: Get a list of localized settings for a specific scoped setting.

#### `POST /scoped-settings/{scoped_setting}/localized-settings`
**Description**: Store localized settings for a specific scoped setting.

**Request Body**:

| Name           | Type   | Description |
|----------------|--------|-------------|
|                |        |             |

---

### 5. Localized Settings

#### `GET /localized-settings/{localized_setting}`
**Description**: Retrieve a specific localized setting.

#### `PUT /localized-settings/{localized_setting}`
**Description**: Update a specific localized setting.

**Request Body**:

| Name           | Type   | Description |
|----------------|--------|-------------|
|                |        |             |

#### `DELETE /localized-settings/{localized_setting}`
**Description**: Delete a specific localized setting.

---

### 6. Events

#### `GET /events`
**Description**: Get the list of allowed events.

#### `GET /events/{event}/schema`
**Description**: Retrieve the schema for a specific event.

#### `GET /events/{event}/listeners`
**Description**: Get a list of listeners for a specific event.

#### `POST /events/{event}/listeners`
**Description**: Store a new listener for a specific event.

**Request Body**:

| Name           | Type   | Description |
|----------------|--------|-------------|
|                |        |             |

---

### 7. Event Listeners

#### `PUT /event-listeners/{event_listener}`
**Description**: Update a specific event listener.

**Request Body**:

| Name           | Type   | Description |
|----------------|--------|-------------|
|                |        |             |

#### `DELETE /event-listeners/{event_listener}`
**Description**: Delete a specific event listener.

#### `GET /event-listeners/{event_listener}/actions`
**Description**: Get a list of actions associated with a specific event listener.

#### `POST /event-listeners/{event_listener}/actions`
**Description**: Store a new action for a specific event listener.

**Request Body**:

| Name           | Type   | Description |
|----------------|--------|-------------|
|                |        |             |

---

### 8. Event Actions

#### `GET /event-actions/{event_action}`
**Description**: Retrieve details of a specific event action (including default settings).

#### `PUT /event-actions/{event_action}`
**Description**: Update a specific event action.

**Request Body**:

| Name           | Type   | Description |
|----------------|--------|-------------|
|                |        |             |

#### `DELETE /event-actions/{event_action}`
**Description**: Delete a specific event action.

#### `GET /event-actions/{event_action}/scoped-settings`
**Description**: Get a list of scoped settings for a specific event action.

#### `POST /event-actions/{event_action}/default-settings`
**Description**: Store default settings for a specific event action.

**Request Body**:

| Name           | Type   | Description |
|----------------|--------|-------------|
|                |        |             |

#### `POST /event-actions/{event_action}/scoped-settings`
**Description**: Store scoped settings for a specific event action.

**Request Body**:

| Name           | Type   | Description |
|----------------|--------|-------------|
|                |        |             |