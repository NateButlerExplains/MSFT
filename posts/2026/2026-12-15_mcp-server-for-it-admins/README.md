# Microsoft MCP Server for IT Admins: Five gates before Entra changes

**Released:** 2026‑12‑15 · **Format:** two-sided field poster · **Topics:** AI security · Identity · Microsoft Entra
**LinkedIn post:** *link added after release*

One plain-English sentence can now change an Entra tenant. Microsoft built five gates in front of every write. Side 1 shows the gates. Side 2 shows how to prove what happened and lock it down.

<table>
  <tr>
    <td width="50%" align="center"><img src="preview-side-1.jpg" alt="Side 1: Five gates before Entra changes"><br><b>Side 1 · The gates</b></td>
    <td width="50%" align="center"><img src="preview-side-2.jpg" alt="Side 2: Prove it and lock it down"><br><b>Side 2 · Prove it and lock it down</b></td>
  </tr>
</table>

## Downloads

| File | What it is | Size |
|---|---|---|
| [`2026-12-15_mcp-server-for-it-admins_side-1-five-gates.gif`](2026-12-15_mcp-server-for-it-admins_side-1-five-gates.gif) | Side 1 animation, 1992 × 2490, 8-second loop | 9.7 MB |
| [`2026-12-15_mcp-server-for-it-admins_side-2-prove-and-lock-down.gif`](2026-12-15_mcp-server-for-it-admins_side-2-prove-and-lock-down.gif) | Side 2 animation, 4320 × 5400, 8-second loop | 4.7 MB |
| [`…_side-1-five-gates_print-18x24-300dpi.png`](2026-12-15_mcp-server-for-it-admins_side-1-five-gates_print-18x24-300dpi.png) | Side 1 poster, 18 × 24 in at 300 dpi | 9.7 MB |
| [`…_side-2-prove-and-lock-down_print-18x24-300dpi.png`](2026-12-15_mcp-server-for-it-admins_side-2-prove-and-lock-down_print-18x24-300dpi.png) | Side 2 poster, 18 × 24 in at 300 dpi | 2.2 MB |

## What’s on it

**Side 1:** the ask, what the server is (GA, endpoint `mcp.svc.cloud.microsoft/admin`), and the five gates in order: app permissions, user roles, Assignment required = Yes, tool selection and approval, each with what stops a request. Also `request_access` and the OWASP Agentic Top 10 2026 risks it answers.

**Side 2:** turning on Microsoft Graph activity logs before the first write, a sample KQL query filtered on the server’s app ID, a lock-down checklist, what the server won’t do, limits, and a map to OWASP ASI02, ASI03 and ASI09 and MITRE ATLAS AML.M0027 and AML.M0029.

## Sources

Checked Dec 15, 2026.

- Microsoft Learn: [Overview of Microsoft MCP Server for IT Admins](https://learn.microsoft.com/en-us/graph/mcp-server/overview)
- Microsoft Learn: [Get started with Microsoft MCP Server for IT Admins](https://learn.microsoft.com/en-us/graph/mcp-server/get-started)
- Microsoft Learn: [Access Microsoft Graph activity logs](https://learn.microsoft.com/en-us/graph/microsoft-graph-activity-logs-overview)
- Microsoft Learn: [Restrict a Microsoft Entra app to a set of users](https://learn.microsoft.com/en-us/entra/identity-platform/howto-restrict-your-app-to-a-set-of-users)
- Microsoft Entra blog: [AI is changing access. See how Microsoft Entra helps you stay ahead](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/ai-is-changing-access-see-how-microsoft-entra-helps-you-stay-ahead-/4556456) (Ignite, Nov 2026)
- [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/top-10-for-agentic-applications-2026/)
- [MITRE ATLAS](https://atlas.mitre.org/) mitigations AML.M0027 and AML.M0029

[← Back to all posts](../../../README.md)
