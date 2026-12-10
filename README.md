# Subtitle QC, CPS Validator, SRT/VTT Repair & Burn-In MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-hojicha39-subtitle-qc-burnin-mcp-4c9d096a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-hojicha39-subtitle-qc-burnin-mcp-4c9d096a)

Hosted remote MCP server on Apify for deterministic subtitle QA (Netflix/BBC/YouTube/Shorts CPS, CPL, line-count, overlaps & timing checks), auto-repair with time-shift/FPS drift correction, SRT/WebVTT/ASS export, and FFmpeg `libass` caption burn-in with signed download URLs.

- **Hosted Remote MCP Endpoint:** `https://mcp.apify.com/?tools=alpery/subtitle-qc-burnin-mcp`
- **Apify Store:** https://apify.com/alpery/subtitle-qc-burnin-mcp
- **Docs & Live Page:** https://hojicha39.github.io/subtitle-qc-burnin-mcp/
- **Glama Connector:** https://glama.ai/mcp/connectors/com.apify.mcp/subtitle-qc-cps-validator-srtvtt-repair-and-burn-in

## Quick MCP Client Config (Claude Desktop / Cursor / Windsurf)

```json
{
  "mcpServers": {
    "subtitle-qc-burnin-mcp": {
      "url": "https://mcp.apify.com/?tools=alpery/subtitle-qc-burnin-mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

## AI Media Production MCP Suite

1. **Audit:** [`alpery/video-qc-loudness-mcp`](https://apify.com/alpery/video-qc-loudness-mcp) — Video/Audio Delivery QC, EBU R128 LUFS & Contact Sheet
2. **Master:** [`alpery/audio-loudness-master-mcp`](https://apify.com/alpery/audio-loudness-master-mcp) — Two-Pass EBU R128 Audio Loudness Normalizer & Silence Trimmer
3. **Captions:** [`alpery/subtitle-qc-burnin-mcp`](https://apify.com/alpery/subtitle-qc-burnin-mcp) — Subtitle QC, CPS Validator, SRT/VTT Repair & Burn-In
