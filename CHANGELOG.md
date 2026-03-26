# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.1.0] - 2026-03-26

### Added

- Initial release
- 6 read tools: `getAccountInfo`, `listCampaigns`, `getCampaignPerformance`, `getKeywords`, `getSearchTermReport`, `runGaqlQuery`
- 7 write tools with server-side guardrails: `pauseKeyword`, `enableKeyword`, `updateBid`, `addNegativeKeyword`, `updateCampaignBudget`, `pauseCampaign`, `enableCampaign`
- OAuth 2.0 sign-in flow at `/connect`
- Setup instructions for Claude Desktop, Claude Code, and Codex CLI
