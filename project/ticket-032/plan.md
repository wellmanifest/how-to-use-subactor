# Plan: ticket-032

Close the 3 non-closed `outputSchema` definitions in `operations/dockuri.json` (`subactor_validate_delegation`, `subactor_validate_mcp`, `subactor_parse_repository_remote`) while preserving `authority: "catalog_only_no_execution_grant"`, `grants_execution_authority: false`, and all 4 operation IDs/URIs/`inputSchema` definitions.

Add recursive `_assert_closed_schema` validation and live return-shape parity checks in `operations/test_dockuri_manifest.py` with zero skips and zero edits to `docs/`.
