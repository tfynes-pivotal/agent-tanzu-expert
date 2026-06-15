# agent-tanzu-expert

A demo repository showing off a Tanzu agent buildpack with a skill definition that makes the agent an expert on the VMware Tanzu product portfolio.

This project includes:

- a Tanzu expert skill definition for agent behavior
- manifest configuration for agent deployment
- demo content to illustrate how a buildpack can package an expert skill

## Purpose

Use this repository as a reference for building and publishing an agent that is specialized in Tanzu products. It is intended as a demo to show how a skill definition can be included in the buildpack and surfaced by the agent.

## Contents

- `manifest.yml` — agent deployment manifest
- `AGENTS.md` — agent description and usage notes
- `.agents/skills/SKILL.md` — skill definition for Tanzu expertise

## License

This is a demo repository. Feel free to reuse and adapt the content for your own Tanzu agent experiments.
