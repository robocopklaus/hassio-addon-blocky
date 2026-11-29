# Blocky reaches the Marketplace only as a separate integration, announced by Supervisor discovery

Home Assistant 2026.11 built HACS into core as the **Marketplace**. It carries community integrations, dashboard cards, themes and templates, and **never an add-on**. Its docs say so explicitly, and it rejects repositories that contain one. Third-party add-ons still have no central catalog. The **Add-on repository** (`repository.yaml`), added by URL, stays this add-on's only channel, and that channel is not deprecated. So the question "how does Blocky get into the Marketplace" has one possible answer: as the **Blocky integration**, a separate artifact that consumes what this add-on exposes. ADR-0013 anticipated exactly this ("if someone builds one, the endpoint above is what it polls"). This ADR records the shape of that integration, and above all where it touches this add-on.

## Decisions

**The Blocky integration lives in its own repository, with its own releases, and only in the Marketplace.** The Marketplace requires one item of one type per repository, and requires the manifest `version` to equal the GitHub release tag. Hosting the integration here would couple its version to semantic-release's add-on tags and mix it into the bump review, the changelog gate (ADR-0010) and `blocky-dev`. Core inclusion is explicitly not a goal: it would require a separate PyPI client library, the quality scale and core's release cadence. Its domain is `blocky`.

**The integration speaks to any Blocky instance, not only this add-on.** Blocking control and status are Blocky's own API on `:4000` and look the same everywhere. The upstream-reachability **Runtime fact** (#334) is this add-on's alone, so the integration offers that sensor only where the status endpoint answers. This add-on is the preferred source, not a precondition.

**This add-on declares `discovery: [blocky]` and announces itself to the Supervisor, and that is compatible with ADR-0013.** ADR-0013's direction rule forbids holding an outward connection and owning state in another system's registry. A discovery message does neither:

- The Supervisor stores and owns the record.
- Its lifecycle is the add-on's own: the Supervisor deletes it when the add-on is uninstalled.
- It carries addressing only, so it holds nothing that can go stale the way a retained MQTT state does.
- Nothing appears in core until the operator confirms the flow.

ADR-0013 rejected the `discovery:` key as *inert without an integration*, not as a breach of the rule. With an integration, the objection falls away. To keep this from becoming the precedent for the next "push X" request, the boundary is fixed: **a discovery payload carries addressing and nothing else**. It never carries a Runtime fact, a state or a credential. Anything beyond addressing goes back through ADR-0013's two tests.

**The discovery payload is the add-on's internal hostname plus its fixed container ports** (the Blocky API port and the status-endpoint port), sent in both configuration modes. The internal hostname lets core reach the add-on over the Supervisor network even when the operator nulls the LAN ports. It also defuses ADR-0013's "the internal hostname is not copy-pasteable" objection, because discovery hands it over and the operator never types it. The ports are the container ports fixed by `config.yaml`; they are not read from the configuration. Reading them from a hand-written custom config would be the format coupling ADR-0004 forbids. An operator who moves Blocky's HTTP port in Custom Config Mode has already left the contract, since the published port mapping breaks too. The status endpoint answers in both modes, so discovery runs in both modes.

**The status document carries an integer `version` field**, starting at `1`. A consumer in another repository, with its own release cadence, now depends on the document. ADR-0013 already made its shape a compatibility surface, and the version makes a break *detectable* instead of silent. Rules:

- Adding a field is not a break; consumers ignore fields they don't know.
- Renaming or removing a field, or changing the `state` vocabulary, bumps `version`.
- On a `version` it does not know, the integration reports its sensor `unavailable` rather than guessing.

## Considered & rejected

- **Listing the add-on itself in the Marketplace.** Not possible: the Marketplace does not install add-ons.
- **Moving the add-on into the "Home Assistant Community Apps" default repository.** It is the only route to native discoverability for the add-on. The cost is adopting that project's base images, CI and release process, giving up semantic-release, the changelog gate (ADR-0010) and the Blocky bump review, and sharing or handing over ownership. Discoverability does not outweigh that.
- **Hosting the integration in this repository.** Rejected for the version-tag coupling and the one-item-per-repository rule described above.
- **Building on an existing third-party integration.** At the time of writing an actively developed one targets this add-on: it uses a different domain, sits outside the catalog, and has an opt-in feature that rewrites this add-on's options through the Supervisor and restarts it. Two others use domain `blocky` outside the catalog. Building our own was chosen over coordinating, to keep control of the listing, the release cadence and what the integration is allowed to do to the add-on.

## Consequences

- **The discovery service name and the integration's domain are both `blocky` and are now coupled.** Renaming either breaks discovery for every install. This is no more reversible than an entity name.
- **Users of the existing third-party `blocky`-domain integrations cannot install the Blocky integration alongside them.** The Marketplace refuses two repositories with the same domain. This is accepted in exchange for the canonical name.
- **Discovery has no effect until the Blocky integration is installed.** Sequencing matters: #334, then discovery in the add-on, then the integration's first release, then the `hacs/default` catalog PR, whose review the docs say takes months. Until the catalog accepts it, operators add the integration to the Marketplace as a custom repository.
- **Statistics entities are deferred.** `/api/stats` needs Blocky's `statistics.enable`, which Standard Mode does not expose. Exposing it is a separate decision about the curated surface (ADR-0006), not a prerequisite for the Marketplace listing.
