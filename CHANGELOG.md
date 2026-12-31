# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.7.0] - 2026-12-31

### Changed
- Development pins: root and dummy Recording Studio `v7.8.0` → `v7.17.0` (`~> 7.17`). Dummy Accessible `v0.55.0` → `v0.70.0` (`~> 0.70`), Trashable `v1.2.3` → `v1.3.4` (`~> 1.3`), Root Switchable `v0.16.1` → `v0.22.1` (`~> 0.22`), Metrics `v0.9.2` → `v0.11.1` (`~> 0.11`), Cache `v0.7.1` → `v0.10.0` (`~> 0.10`). Root and dummy FlatPack `v0.2.0` → `v0.5.42` (`~> 0.5`).
- Gemspec runtime dependencies stay `aws-sdk-s3 ~> 1`, `rails ~> 8.1.0`, and `recording_studio >= 7.0, < 8.0`. There is no gemspec floor on `flat_pack`. Runtime does not change.
- Security: lockfile-only dependency updates (action_text-trix 2.1.19 → 2.1.21, bootsnap 1.26.0 → 1.27.1, brakeman 8.1.0 → 8.1.1, crass 1.0.8 → 1.0.10, kamal 2.12.0 → 2.13.0, net-ssh 7.3.8 → 7.3.11, nokogiri 1.19.7 → 1.20.0, puma 8.1.1 → 8.2.1, rack 3.2.8 → 3.2.9, rdoc 8.1.0 → 8.2.0, simplecov 1.3.2 → 1.3.3, websocket-driver 0.8.2 → 0.9.2, websocket-extensions 0.1.5 → 0.3.0). Dummy `net-scp` stays 4.1.0 and `net-sftp` stays 4.0.0. Dummy lock has no `openssl` gem.
- Ruby 3.3.14 (.ruby-version) for CVE-2026-132825.

### Upgrade notes
- Bump to `recording_studio_artifacts` `0.7.0`.
- No artifacts schema change. Hosts already on Recording Studio `>= 7.0, < 8.0` keep that gemspec range.
- Development and dummy Gemfiles that pin these GitHub tags should use the tags above. Accessible 0.70 requires Recording Studio `>= 7.7.0`.
- Hosts MUST run any Recording Studio migrations added after 7.8 if they have not. This gem does not ship them.

## [0.6.0] - 2026-11-19

### Changed
- Development pins: root and dummy Recording Studio `v7.7.1` → `v7.8.0` (`~> 7.8`). Dummy Accessible `v0.54.0` → `v0.55.0` (`~> 0.55`), Trashable `v1.2.0` → `v1.2.3` (`~> 1.2`), Root Switchable `v0.16.0` → `v0.16.1` (`~> 0.16`), Metrics `v0.9.1` → `v0.9.2` (`~> 0.9`), Cache `v0.7.0` → `v0.7.1` (`~> 0.7`). Root and dummy FlatPack `v0.1.378` → `v0.2.0` (`~> 0.2`).
- Dummy importmap drops the manual `flat_pack/heroicons` pin. FlatPack 0.2 renders icons on the server.
- Gemspec `recording_studio` range stays `>= 7.0, < 8.0`. There is no gemspec floor on `flat_pack`.

### Upgrade notes
- Bump to `recording_studio_artifacts` `0.6.0`.
- No artifacts schema change. Hosts already on Recording Studio `>= 7.0, < 8.0` keep that gemspec range.
- Hosts MUST run the Recording Studio 7.4, 7.5 and 7.7 migrations if they have not. This gem does not ship them, and the dummy app does not copy them.
- flat_pack 0.2.0 is supported; hosts moving to 0.2 must remove the manual `flat_pack/heroicons` importmap pin and any `flat-pack--icon` controller registration.
- Development and dummy Gemfiles that pin these GitHub tags should use the tags above. Accessible 0.55 requires Recording Studio `>= 7.7.0`.

## [0.5.2] - 2026-11-18

### Changed
- Development pins: root and dummy Recording Studio `v7.4.0` → `v7.7.1`. Dummy Accessible `v0.45.1` → `v0.54.0`, Trashable `v1.0.0` → `v1.2.0`, Metrics `v0.9.0` → `v0.9.1`. Root Switchable stays `v0.16.0`. Cache stays `v0.7.0`. Root and dummy FlatPack `v0.1.377` → `v0.1.378`.
- Gemspec `recording_studio` range stays `>= 7.0, < 8.0`.

### Upgrade notes
- Bump to `recording_studio_artifacts` `0.5.2`.
- No artifacts schema change. Hosts already on Recording Studio `>= 7.0, < 8.0` keep that gemspec range.
- Development and dummy Gemfiles that pin these GitHub tags should use the tags above. Accessible 0.54 requires Recording Studio `>= 7.7.0`.
- Recording Studio 7.4, 7.5, and 7.7 add root-index migrations. Hosts run those core migrations. This gem does not ship them, and the dummy app does not copy them.

## [0.5.1] - 2026-11-16

### Changed
- Development pins move to each git dependency's latest GitHub release. Root and dummy Recording Studio `v7.0.0` → `v7.3.0`. Dummy Accessible `v0.43.1` → `v0.45.1`, Trashable `v0.16.1` → `v1.0.0`, Root Switchable `v0.15.1` → `v0.16.0`, Metrics `v0.8.0` → `v0.9.0`, Cache `v0.6.3` → `v0.7.0`. Root and dummy FlatPack `v0.1.366` → `v0.1.377`.
- Development pins: root and dummy Recording Studio `v7.3.0` → `v7.4.0`. Gemspec range stays `>= 7.0, < 8.0`.
- Root and dummy locks: `puma` `8.0.2` → `8.1.1` (GHSA-86xc-wrr9-xmmq, GHSA-jm4r-w4xx-qxw7, GHSA-m5xw-3hrw-qcmf, GHSA-r885-m39c-939g, GHSA-rf6g-xhmp-gm7v, GHSA-x646-wp7c-h9mg, GHSA-xw3h-pgr9-3vg7).
- Gemspec `recording_studio` range stays `>= 7.0, < 8.0`.

### Upgrade notes
- Bump to `recording_studio_artifacts` `0.5.1`.
- No artifacts schema change. Hosts already on Recording Studio `>= 7.0, < 8.0` keep that gemspec range.
- Development and dummy Gemfiles that pin these GitHub tags should use the tags above. Accessible 0.45 requires Trashable `>= 0.17.0`. Root Switchable 0.16 requires Accessible `>= 0.44.0`, Metrics `>= 0.9.0`, and FlatPack `>= 0.1.341`.
- Development and dummy Gemfiles that pin Recording Studio should use `v7.4.0`.
- Recording Studio 7.4.0 adds `index_rs_recordings_on_root_type_created_at_id`. Hosts run the core migration. This gem does not ship it.
- Hosts that still lock `puma` `8.0.2` should update that lock to `>= 8.0.3`. This repo's development locks use `8.1.1`.

## [0.5.0] - 2026-11-15

### Changed
- Gemspec `recording_studio` dependency `>= 4.2, < 8.0` → `>= 7.0, < 8.0`.
- Development pins: Recording Studio `v6.10.0` → `v7.0.0` on the root and dummy Gemfiles. Dummy Accessible `v0.37.0` → `v0.43.1`, Trashable `v0.14.1` → `v0.16.1`, Root Switchable `v0.15.0` → `v0.15.1`. Metrics stays `v0.8.0`, Cache stays `v0.6.3`, and FlatPack stays `v0.1.366`. Those three already resolve with Recording Studio 7.
- Dummy seeds and tests that created a root through `RecordingStudio.root_recording_for` now call `RecordingStudio.create_root_recording!`. On core 7, `root_recording_for` only finds a root.
- Dummy lock: `msgpack` `1.8.5` → `1.8.7` (GHSA-73v3-wf97-vpgj / CVE-2026-126366).

### Upgrade notes
- Bump to `recording_studio_artifacts` `0.5.0`.
- Hosts need Recording Studio `>= 7.0, < 8.0`.
- No artifacts schema change. Core 7 adds no migration for the root split. This gem declares no `one_per_parent` type, so do not generate `recording_studio:single_child_index` for it.
- Dummy hosts that still lock `msgpack` `1.8.5` should update that lock to `>= 1.8.7`.
- Call sites that created a root by calling `root_recording_for` call `create_root_recording!` with an actor. Lookup sites stay on `root_recording_for` and handle `nil`.

## [0.4.9] - 2026-11-14

### Changed
- Allow recording_studio < 8.0 (core 7 phase 1)

### Upgrade notes
- Bump to `recording_studio_artifacts` `0.4.9`.
- Gemspec `recording_studio` upper bound is `< 8.0`. The floor stays `>= 4.2`. Core 7 is inside the range. Development Gemfiles stay on the core 6.x tags from 0.4.8.

## [0.4.8] - 2026-11-14

### Fixed
- `recording_studio_artifacts:migrations` gives each copied file a later timestamp than the one before it, including files already in the host `db/migrate`. Copying `create_recording_studio_artifacts` and `add_revision_and_purge_fields` in the same second used to stamp both with that second. Rails then sorts `add_revision` before `create_table`, so `db:migrate` fails.

### Changed
- The gem suite enforces 94% line coverage (SimpleCov, `app/` and `lib/`).
- Dummy and root GitHub tags: Recording Studio `v6.7.0` → `v6.10.0`, Accessible `v0.31.0` → `v0.37.0`, Trashable `v0.14.0` → `v0.14.1`, FlatPack `v0.1.356` → `v0.1.366`. Root Switchable stays `v0.15.0`, Metrics stays `v0.8.0`, and Cache stays `v0.6.3`. The gemspec `recording_studio` range stays `>= 4.2, < 7`.
- Dummy copies core migration `20261114090000_add_root_recording_id_to_recording_studio_events` so Recording Studio 6.9+ can write events. Accessible's manage-access actor scope is set to `User.order(:email)`.
- Dummy and root GitHub tags: Recording Studio `v4.7.0` / `v4.6.0` → `v6.7.0`, Accessible `v0.18.0` → `v0.31.0`, Trashable `v0.11.0` → `v0.14.0`, Root Switchable `v0.9.0` → `v0.15.0`, Metrics `v0.2.0` → `v0.8.0`, Cache `v0.5.0` → `v0.6.3`, FlatPack `v0.1.196` → `v0.1.356`. The root Gemfile also pins FlatPack from GitHub because core 6.7 depends on `flat_pack >= 0.1.315` and that gem is not on RubyGems. The gemspec `recording_studio` range stays `>= 4.2, < 7`.
- Dummy host follows core 6.7 write and layout contracts: `config.authorize_write` requires an actor, authenticated screens use `recording_studio_layout`, and page nav uses `content_for(:title)` plus `flat_pack_page_nav`. FlatPack cards no longer take `style:`. Root Switchable lists Accessible `:view` roots, and seeds plus switcher tests grant owner access. `view_component` is `4.24.0`, so the dummy bundler-audit ignore for GHSA-8qw7-6phv-7q6p is removed.

### Upgrade notes
- Bump to `recording_studio_artifacts` `0.4.8`.
- No new migration. Hosts that already ran the artifacts migrations do not need to generate them again.
- Hosts that generated both artifacts migrations in the same second and have not migrated should delete those files and run `bin/rails generate recording_studio_artifacts:migrations` again.
- No gemspec dependency change.

## [0.4.7] - 2026-11-06

### Changed
- Development lockfiles: Rails `8.1.4` → `8.1.4.1`, `nokogiri` `1.19.4` → `1.19.7`, `loofah` `2.25.2` → `2.25.3`, `rails-html-sanitizer` `1.7.1` → `1.7.2`. `rack` stays `3.2.8`. Dummy `net-ssh` stays `7.3.8`.
- Dummy Sign out FlatPack Button uses `href:` instead of `url:`. On FlatPack ≥ 0.1.177, `url:` is not a parameter and rendered a dead `<button url="…">`.

### Upgrade notes
- Bump to `recording_studio_artifacts` `0.4.7`.
- No migration. Hosts that still lock Rails `8.1.4`, `nokogiri` `< 1.19.5`, `loofah` `< 2.25.3`, or `rails-html-sanitizer` `< 1.7.2` should update those locks.

## [0.4.6] - 2026-11-02

### Changed
- `Configuration#to_h` reports hook counts through core's public `Hooks#registered_counts`. The `hooks_registered` hash shape is unchanged.
- Dummy Root Switchable `internal_route?` rescues `ActionController::RoutingError` only.
- Stop tracking generated SimpleCov output (`coverage/` and `test/dummy/coverage/`) and ignore those directories.
- Delete dummy `test/dummy/install_page.html` (dumped layout HTML that included a CSRF token).
- Development lockfiles: `rack` `3.2.7` → `3.2.8` (GHSA-2j8w-xcrc-x985, GHSA-5v64-555j-wjxm, GHSA-p8x9-v4hv-2w4g, GHSA-wvg4-6p58-3gh3).

### Upgrade notes
- Bump to `recording_studio_artifacts` `0.4.6`.
- No migration. Hosts that still lock `rack` `3.2.7` should update that lock to `>= 3.2.8`.
- `to_h[:hooks_registered]` stays a map of hook event name to count.

## [0.4.5] - 2026-10-29

### Changed
- Gemspec `recording_studio` dependency `~> 4.2` → `>= 4.2, < 7`. `~> 4.2` only allowed 4.x (`>= 4.2`, `< 5`), so a host on core 6.x could not bundle this gem. The new range keeps the 4.2 floor and allows 5.x and 6.x. Core 6.3.0 still provides `RecordingStudio::Hooks`, `RecordingStudio::Services::BaseService`, and `RecordingStudio::Capabilities.include_for`. Core 7 is not released, so it stays outside the range.
- Development Ruby pin `.ruby-version` `3.3.6` → `3.3.13` (root and dummy). GitHub `ubuntu-latest` is Ubuntu 26.04, and ruby-builder has no 3.3.6 build for that image. `3.3.13` is the latest 3.3 patch published for it. The gemspec Ruby floor stays `>= 3.3.0`.
- Dummy lock: `crass` `1.0.7` → `1.0.8` (GHSA-pq4g-8rxf-4g29) and `net-ssh` `7.3.3` → `7.3.8` (GHSA-3x7f-q7wf-fp73, GHSA-ggxh-cfwq-5xqc, GHSA-pfqh-p9vh-wx4p, GHSA-qpg5-fx6p-8cq3, GHSA-r75w-7fhp-84w8, GHSA-rpq3-v334-f5pm, GHSA-vxj5-fg65-x765).
- `view_component` stays `4.12.0` because `flat_pack` `v0.1.196` requires `~> 4.12.0`. GHSA-8qw7-6phv-7q6p (fixed in `>= 4.14`) is listed in `test/dummy/config/bundler-audit.yml` until the dummy can move to `flat_pack` `v0.1.311`.

### Upgrade notes
- Bump to `recording_studio_artifacts` `0.4.5`.
- No migration. Hosts on Recording Studio 4.2 through 6.x can bundle this release. A future core 7 needs a later artifacts release.
- Dummy and gem-suite GitHub tags stay on Recording Studio 4.x (`v4.7.0` and `v4.6.0`). Those tags are still inside the range.

## [0.4.0] - 2026-10-08

### Added
- `RecordingStudioArtifacts.unpublish(id:)` deletes the R2 object, purges the
  public URL, and **destroys** the Artifact row.
- Artifact `before_destroy` CDN cleanup so destroying a row does not leave R2 orphans.
- Integer `revision` column; each publish/update bumps it and passes it to
  `PublishArtifactJob`.
- `purge_error` / `purged_at` columns for purge outcomes after a successful upload.
- Docs: public bearer-URL warnings (UUID is not access control; separate domain for
  user-content HTML) in README and [`docs/CDN.md`](docs/CDN.md).

### Changed
- Publish serializes per artifact with a DB row lock (`with_lock`) and skips stale
  revisions so out-of-order jobs never flip status/etag on a newer revision.
- Once R2 upload succeeds, the artifact is marked `published`. Purge failures no
  longer mark the artifact failed or trigger re-upload retries.
- `PublishArtifactJob` sets `enqueue_after_transaction_commit = true` and raises
  when the artifact row is missing (no silent return that leaves `pending` forever).
- `aws-sdk-s3` is a gemspec runtime dependency. Hosts no longer add it manually.
- Upload `LoadError` (and other failures) mark the artifact `failed` so it cannot
  stick in `uploading`.

### Upgrade notes
- Bump to `recording_studio_artifacts` `0.4.0`.
- Run `bin/rails generate recording_studio_artifacts:migrations` then `db:migrate`
  (adds `revision`, `purge_error`, `purged_at`).
- Remove any host `gem "aws-sdk-s3"` that existed only for this gem (optional cleanup).
- Drain or ignore in-flight `PublishArtifactJob` jobs enqueued with a single
  `artifact_id` argument; 0.4.0 jobs take `(artifact_id, revision)`.
- `publish` / `update` / public URL shape stay backward compatible for Embeddable.

## [0.3.0] - 2026-10-07

### Added
- Cloudflare R2 CDN publish: `Artifact` model, `RecordingStudioArtifacts.publish` /
  `.update` service API, `PublishArtifactJob`, optional Cloudflare cache purge.
- Host config via `ARTIFACT_CDN_*` ENV, initializer attrs, and
  `credentials.dig(:recording_studio_artifacts, :cdn, ...)`.
- Docs: [`docs/CDN.md`](docs/CDN.md) for DNS/R2 custom domain ownership and consumer usage.
- Dummy MemoryStorage wiring + integration tests for stable URL overwrite-on-update.

### Changed
- Renamed gem identity from the addon template to `recording_studio_artifacts` (`0.3.0`).
- Dummy and root GitHub tags: Recording Studio `v4.2.1` → `v4.2.2`.

### Upgrade notes
- Point host and dummy Gemfiles at Recording Studio `v4.2.2`.
- Run `bin/rails generate recording_studio_artifacts:migrations` then `db:migrate`.
- Set `ARTIFACT_CDN_*` (or credentials) and add `gem "aws-sdk-s3"` in production hosts.
- Hosts own R2 custom domain / DNS; the gem only reads configured public domain + path.

## [0.2.3] - 2026-10-01

### Changed
- Dummy and root GitHub tags: Recording Studio `v4.2.0` → `v4.2.1`, Accessible `v0.9.1` → `v0.10.1`, Root Switchable `v0.5.0` → `v0.5.1`, FlatPack `v0.1.177` → `v0.1.196`.
- Root and dummy lockfiles refreshed to current releases, including Rails `8.1.4`. The gem test suite requires `minitest-mock` because Minitest 6 moved `Object#stub` out of minitest.
- Dummy `image_processing` constraint `~> 1.2` → `~> 2.2`. `ruby-vips` is a direct dependency with `require: false`, because image_processing 2 treats the processor as optional and the app should boot before libvips is installed.
- Dummy schema includes the Accessible 0.10 `recording_studio_access_invitations` table.

### Fixed
- Dummy Tailwind now scans the installed FlatPack components and Recording Studio views. `tailwindcss:build` links those engines under `test/dummy/vendor/engines`, because git gems are checked out as `bundler/gems/<name>-<rev>` and the old `vendor/bundle/**/flatpack/` glob never matched.
- Dummy layouts load `flat_pack/application` (component CSS such as `.fp-button`) on both the Devise layout and the Recording Studio default layout.
- Dummy importmap pins `flat_pack/tiptap` and `flat_pack/local_time`, matching the FlatPack install contract.

### Upgrade notes
- Point host and dummy Gemfiles at Recording Studio `v4.2.1`, Accessible `v0.10.1`, Root Switchable `v0.5.1`, and FlatPack `v0.1.196`.
- Run `bin/rails generate recording_studio_accessible:migrations`, then `bin/rails db:migrate`, to add access invitations.
- Rebuild Tailwind after the FlatPack tag bump: `bin/rails tailwindcss:build`.
- Hosts still on `gem "image_processing", "~> 1.2"` should move to `~> 2.2` and add `gem "ruby-vips"` (or `gem "mini_magick"`).

## [0.2.2] - 2026-09-11

### Changed
- Gemspec `recording_studio` floor `~> 4.1` → `~> 4.2` so copied addons match Accessible 0.7+.
- Dummy Accessible tag `v0.6.0` → `v0.9.1`; FlatPack tag `v0.1.133` → `v0.1.177`. Recording Studio stays `v4.2.0`; Root Switchable stays `v0.5.0`.
- Root `Gemfile.lock` Rails `8.1.1` → `8.1.3.1` (with `json` `2.21.2`, `mail` `2.9.1`, `nokogiri` `1.19.4`) to match the dummy host lock and Active Storage CVE-2026-66066.
- Extra Cloud Agent skills now come from the plugin catalog (`skill-sources.json`) instead of a hardcoded extra URL. A missing or invalid catalog is skipped so Recording Studio skills still fetch. Failures still warn and exit 0.
- Docs and pin tests no longer mention `recording_studio/v3.0.0`, FlatPack `v0.1.133`, or Accessible `v0.6.0`.

### Added
- After skills, the Cloud Agent fetch hook lists plugin `*.mdc` rules from `RecordingStudio_cursor_plugin` into `.cursor/rules/` (gitignored, not packaged). A missing rules directory warns and skips. Failures still exit 0.
- Cloud Agent skill-fetch hook so copied addons load Recording Studio skills at Build time. `.cursor/environment.json` names the environment `recording-studio-gem-template`. `install` is `.cursor/install.sh`, which runs `.cursor/fetch-skills.sh` after provisioning. `snapshot` is omitted on purpose so Builds run install instead of reusing a laptop Personal snapshot. The script lists `recording-studio-*` skill ids from the public GitHub contents API and writes each `SKILL.md` into `.cursor/skills/` (gitignored, not packaged). Failures warn and still exit 0.
- Dummy Accessible migration for `depends_on_recording_id` (Accessible 0.8+).

### Upgrade notes
- Bump addon gemspecs to `spec.add_dependency "recording_studio", "~> 4.2"`.
- Point host/dummy Gemfiles at Accessible `v0.9.1` and FlatPack `v0.1.177` (Recording Studio tag stays `v4.2.0`).
- Run `bin/rails generate recording_studio_accessible:migrations` then `bin/rails db:migrate`. Do not hand-edit Accessible tables.
- Rebuild Tailwind after the FlatPack tag bump: `bin/rails tailwindcss:build`.
- Align root gem-suite `Gemfile.lock` Rails to `8.1.3.1` if it is still on `8.1.1`.

## [0.2.1] - 2026-09-01

### Added
- Full Cloud Agent development environment. `.cursor/install.sh` now provisions the whole stack at Build time on Cursor's default image — Ruby (pinned by `.ruby-version`), PostgreSQL 16, gem dependencies for both the gem and the dummy host app, the seeded dummy database, and compiled Tailwind/FlatPack CSS — then runs the existing `.cursor/fetch-skills.sh`. `snapshot` stays omitted so Builds run `install` as before.
- `.cursor/start.sh` per-boot hook that starts PostgreSQL and waits for readiness.
- `.cursor/environment.json` now declares `start` plus `rails-server` and `tailwind-watch` terminals and exposes port 3000, so a fresh Cloud Agent boots straight into a running, signed-in-ready dummy app.

### Notes
- The install script is idempotent; running it against a warm machine reuses the existing Ruby, packages, and gems.
- No gem runtime code changed. `.cursor/` files are excluded from the packaged gem.

## [0.2.0] - 2026-08-21

New addons copied from this template are born on Recording Studio 4.x.

### Added
- Gemspec dependency `recording_studio`, `~> 4.1`
- Dummy host wiring for Accessible (`enable_capability(:accessible, on: Workspace)`) and an opt-in `RecordingStudio::Capabilities::Example.to` mixin. `.to` wraps core 4.2.0 `include_for` (not a fourth verb, and not a raw `enable_capability` / `set_capability_options` path). Installing the gem does not enable the mixin globally; only dummy Workspace opts in.
- `bin/rename_gem` leftover-identity rewrite/verification for README, homepage, and changelog URLs that still point at the addon template homepage

### Changed
- Dummy GitHub tags: Recording Studio `v4.2.0`, Accessible `v0.6.0`, Root Switchable `v0.5.0`, FlatPack `v0.1.133`
- Dummy authenticated layout is Recording Studio's default layout plus FlatPack CSS/JS; Devise keeps its own sign-in layout
- Dummy app security pins: Rails `8.1.3.1`, `json` `2.21.2`, `mail` `2.9.1`, Brakeman `8.0.6`
- Require `RecordingStudio::Hooks` and `RecordingStudio::Services::BaseService` from core instead of shipping copies

### Removed
- Copied `lib/recording_studio_artifacts/hooks.rb` and `lib/recording_studio_artifacts/services/base_service.rb`
- Product-shipped `ExampleService`
- Custom `flat_pack_sidebar` authenticated shell

### Upgrade notes
- Point dummy or host Gemfiles at Recording Studio `v4.2.0` (not `recording_studio/v3.0.0`)
- Add `spec.add_dependency "recording_studio", "~> 4.1"` to addon gemspecs
- Include `RecordingStudio::UsesDefaultLayout` (or set `layout "recording_studio/default_layout"`) for authenticated screens
- Delete any copied Hooks or BaseService files and require the core classes
- Keep recordable declarations; they are required, not a v3-only concern
- If Accessible is bundled, call `RecordingStudio.enable_capability(:accessible, on: Workspace)` (or your root type)

## [0.1.2] - 2026-07-21

### Changed
- Bumped the dummy app FlatPack dependency from `v0.1.33` to `v0.1.129`

## [0.1.1] - 2026-04-28

### Changed
- Bumped the dummy app FlatPack dependency from `0.1.2` to `0.1.33` and pinned it by tag in `test/dummy/Gemfile`

## [0.1.0] - 2025-12-04

### Added
- Initial release
- Rails mountable engine structure
- PostgreSQL with UUID primary keys support
- TailwindCSS v4 integration
- GitHub Codespaces devcontainer configuration
- Docker Compose setup with PostgreSQL and Redis
- Install generator for host applications
- Comprehensive README and documentation
- Basic test suite with Minitest

[Unreleased]: https://github.com/bowerbird-app/RecordingStudio_artifacts/compare/v0.7.0...HEAD
[0.7.0]: https://github.com/bowerbird-app/RecordingStudio_artifacts/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/bowerbird-app/RecordingStudio_artifacts/compare/v0.5.2...v0.6.0
[0.5.2]: https://github.com/bowerbird-app/RecordingStudio_artifacts/compare/v0.5.1...v0.5.2
[0.2.3]: https://github.com/bowerbird-app/RecordingStudio_artifacts/releases/tag/v0.2.3
[0.2.2]: https://github.com/bowerbird-app/RecordingStudio_artifacts/releases/tag/v0.2.2
[0.2.1]: https://github.com/bowerbird-app/RecordingStudio_artifacts/releases/tag/v0.2.1
[0.2.0]: https://github.com/bowerbird-app/RecordingStudio_artifacts/releases/tag/v0.2.0
[0.1.2]: https://github.com/bowerbird-app/RecordingStudio_artifacts/releases/tag/v0.1.2
[0.1.1]: https://github.com/bowerbird-app/RecordingStudio_artifacts/releases/tag/v0.1.1
[0.1.0]: https://github.com/bowerbird-app/RecordingStudio_artifacts/releases/tag/v0.1.0
