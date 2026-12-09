# Fomr

The `fomr` MCP server lets you create, publish and manage online forms in the user's Fomr account.

- Start with `get_account` to check the user's permissions and plan.
- Read `get_blueprint_guide` before writing a Form Blueprint.
- Edits change the form's draft only. Publishing is a separate action: ask the user before calling `publish_form`.
- For background images, use `search_unsplash_photos` and `set_form_background_image`.
- Deleting a form moves it to Trash; `restore_form` brings it back.
- Organization settings, domain verification and integration setup happen in the Fomr app, not through these tools.
