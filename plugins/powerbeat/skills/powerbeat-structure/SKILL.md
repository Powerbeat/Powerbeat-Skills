---
name: powerbeat-structure
description: Build or update the private 3D House shown in Powerbeat, from an existing model or a from-zero brief. Use for House authoring, package validation, revision review and upload; not ordinary home Energy questions.
---

# Author a Powerbeat House

Start with `structure_get_status` for the chosen site and read the cloud resource
powerbeat://structure/guide. The cloud server's create_structure prompt guides
setup. Run the toolkit with the commands from status, which pin the required
version.
The toolkit runs through Bun on the customer's machine with their Blender.

Choose bring a model or from zero based on the person's inputs. Keep source
models, plans and photos private. For from zero, use the modelling guide and
house-spec resource, agree on the spec and review massing before details.
The starter blocks are not a full parametric house generator.

Use `structure_local_doctor` and `structure_local_inspect` before building.
Use `structure_local_guide` if the host cannot read resources. For from zero,
`structure_local_model_build` runs the approved project generator.
`structure_local_build` starts a job; poll `structure_local_job_status` instead
of starting another build. Review `structure_local_render` images and the real
viewer from `structure_local_preview`. Run `structure_local_verify`, then
`structure_local_export`. CLI commands with --json are the fallback for hosts
without local MCP support.

Upload only the finished package and its recipe. `structure_push_begin` takes
push.begin from the export; when it answers unchanged, the House is already
there. Otherwise it returns a short ticket; pass it with its endpoint unchanged
to `structure_local_upload`, then call `structure_push_complete`. Views follow the same pattern with
`structure_push_views_begin`, `structure_local_upload`, and
`structure_push_views_complete`. A ticket lasts 15 minutes; `structure_push_grants`
renews it. The local side talks only to Powerbeat's proxy (or loopback in
development), never S3, and never needs an OAuth token. Do not send model bytes
in MCP messages.
If authoring tools or the toolkit download are unavailable, explain that limit;
do not claim installation, upload or verification succeeded.

Use `structure_get_revision` to inspect validation issues, bindings, provenance
and recipe changes. `structure_request_activation` answers needs_click with the
review URL to hand to the person. Failed packages need a corrected new revision, not repeated
completion of the failed one. An upload or activation request is not publication:
a person opens the review URL, checks the House and clicks Publish in MY.
Do not click Publish on their behalf or use a platform-admin membership bypass.
