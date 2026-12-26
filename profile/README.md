<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="VMArea: isolated computers for AI agents, plus CI runners and Cloud VMs" width="100%">
</picture>
</p>

VMArea runs [sandboxes for AI agents](https://vmarea.com/en/sandboxes/), [runners for GitHub Actions](https://vmarea.com/en/runners/) (beta) and [Cloud VMs](https://vmarea.com/en/vms/), paid from one balance.

<p>
  <a href="https://docs.vmarea.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/docs-dark.svg"><img src="assets/docs-light.svg" alt="" width="16" height="16" align="absmiddle"></picture>&nbsp;Docs</a>&nbsp;&nbsp;
  <a href="https://app.vmarea.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/dashboard-dark.svg"><img src="assets/dashboard-light.svg" alt="" width="16" height="16" align="absmiddle"></picture>&nbsp;Dashboard</a>&nbsp;&nbsp;
  <a href="https://status.vmarea.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status-dark.svg"><img src="assets/status-light.svg" alt="" width="16" height="16" align="absmiddle"></picture>&nbsp;Status</a>&nbsp;&nbsp;
  <a href="https://vmarea.com/en/contact/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/support-dark.svg"><img src="assets/support-light.svg" alt="" width="16" height="16" align="absmiddle"></picture>&nbsp;Support</a>&nbsp;&nbsp;
  <a href="https://vmarea.com/en/changelog/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/changelog-dark.svg"><img src="assets/changelog-light.svg" alt="" width="16" height="16" align="absmiddle"></picture>&nbsp;Changelog</a>
</p>

### Start here

```sh
npm install @vmarea/sdk    # TypeScript
pip install vmarea         # Python
```

[Create an API key](https://app.vmarea.com/api-keys) and follow the [sandbox quickstart](https://docs.vmarea.com/en/sandboxes/quickstart/). To run GitHub Actions jobs, start with the [CI quickstart](https://docs.vmarea.com/en/ci-runners/quickstart/).

### Repositories

| Repository | What it is |
|---|---|
| [sdks](https://github.com/VMArea/sdks) | TypeScript and Python clients for the VMArea API |
| [mcp-server](https://github.com/VMArea/mcp-server) | Sandboxes, CI and Cloud VMs as tools for AI agents |
| [cloud-images](https://github.com/VMArea/cloud-images) | Tested and signed Linux and FreeBSD images for KVM and QEMU |
| [app-recipes](https://github.com/VMArea/app-recipes) | Install scripts for self-hosted apps on Ubuntu 24.04 |
| [runner-patch](https://github.com/VMArea/runner-patch) | The change we make to the GitHub Actions runner |

Report security problems to [security@vmarea.com](mailto:security@vmarea.com). VMArea is operated by RENEWBYTE LABS LTD.
