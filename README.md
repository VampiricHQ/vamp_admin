# vamp_admin

Register a resource once, then render a staff list, detail page and ordinary HTML forms with the same field declarations. This Blood 0.0.24 extension uses the pinned `html` package and requests no runtime capabilities. The application owns routing, policies, sessions and persistence.

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Register resources and check staff permissions before exposing any admin routes.

From a generated Vampiric app, run the following.

```sh
blood pkg add github:VampiricHQ/vamp_admin@v0.0.1
blood check
```

## Declare an admin resource

In `app/admin/events.blood`, keep the ordered field list with the admin registration. Supply policy decisions from the current request. All access flags default to false. Fields default to read only.

```blood
priv fn event_admin(can_list: bool) -> vamp_admin.Resource {
    vamp_admin.Resource {
        key: "events", label: "Events", visible: can_list,
        fields: [
            .{ key: "title", label: "Title", input: .Text },
            .{ key: "category", label: "Category" },
            .{ key: "notes", label: "Staff notes", listed: false, input: .Multiline },
        ],
    }
}
```

Call `vamp_admin.register([events, members])?` to validate the registry at boot. This checks the declarations without modifying global state. The `navigation` helper repeats validation on the request's registry and links only visible resources. Omit fields the viewer must never see. Setting `listed: false` hides a field in the table while retaining it in details and, when writable, forms.

## Project allowed records

A controller scopes its database query first, then constructs display rows. For example, after an authorized lookup in one organization and a fresh check of the current role, build the following projection.

```blood
let events = event_admin(can_list)
let row = vamp_admin.Row {
    id: "42", version: 3,
    readable: can_read, editable: can_update,
    values: [("title", "Concert"), ("category", "Music"), ("notes", "Setup at 3")],
}
let nav = vamp_admin.navigation([events])?
let page = vamp_admin.index(events, [row])?
let content = html.Html.concat([nav, page])
```

Use `vamp_permissions.scope_for(actor, rules, "read", "event")` for a collection policy and `vamp_permissions.can(actor, rules, "update", "event", record)` for each edit decision, or use your own policy. Apply scope before counting and paginating. The table skips unreadable rows and accepts just the listed values. Detail and write operations require exactly one value per declared field. Any unknown or duplicate attribute fails. Display values, labels, tokens and error messages are escaped by `html.strict`.

Resource and field keys start with a lowercase letter and contain only lowercase ASCII letters, digits and underscores. Keys are limited to 64 bytes and a resource has 1–64 fields. Keep `id`, `token`, `_method` and `lock_version` outside field declarations. Record IDs are 1–128 ASCII letters, digits, hyphens or underscores. The ID `new` is reserved. Numeric strings and canonical UUIDs work.

## Register only the routes you intend to serve

| Request | View or controller helper |
| --- | --- |
| GET `/admin/events` | `index(events, rows)` |
| GET `/admin/events/42` | `show(events, row)` |
| GET `/admin/events/42/edit` | `edit(events, row, visit.form_token)` |
| GET `/admin/events/new` | `create_form(events, visit.form_token)` when `events.creatable` |
| POST `/admin/events` | `create_fields(events)` returns the writable attribute names |
| POST `/admin/events/42` with PATCH override | `update_fields(events, row)` returns the writable attribute names |
| POST `/admin/events/42` with DELETE override | `authorize_delete(events, row)` requires `row.deletable` independently of editing |

Register `new` before a dynamic member route. Include `delete_form(events, row, visit.form_token)` as a separate sibling of the editor when deletion is available. The forms post a session token. Edits and deletes include a positive `lock_version` and a method override.

1. Resolve a current authenticated actor on every request. Send `Cache-Control: no-store`. For writes use `vamp_server.mutation_input` with a configured trusted authority and `vamp_web.mutation_session` to verify the session, origin and token before using the resolved verb.
2. Reload the actor's current capabilities and scoped record. Derive the flags on the server. Use the matching helper for the verified operation, then pass those keys to `vamp_web.mutation_form(pairs, grant.verb, keys)`. Use an empty key list for deletion. Reject unknown, repeated and missing fields.
3. Validate the typed attributes. On error, a fourth argument to `edit` displays the message. For a create rerender, pass the submitted values in `create_fields` order and a message to `create_form`.
4. Constrain every write by the authorized scope, record ID and submitted version in a transaction. Increment the version on success. Preserve submitted values on a conflict and redirect after success. Keep tenant and owner assignments under server control.

This package provides rendered fragments and field allowlists. It cannot establish the truth of an application-supplied policy flag or perform database writes. It installs no endpoints or identity provider.

## Development

Run `blood check && blood lint && blood test --engine native` in this repository. The tests exercise registration, denial, field projection, links, escaped values, versioned forms and separate mutation grants.
