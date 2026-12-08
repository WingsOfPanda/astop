# Working on astop

Keep astop a read-only monitor for Ascend NPUs. The `nvtop` names in the C code are intentional; preserve upstream notices when moving that code.

- **Telemetry:** Distinguish a failed driver query from a measured zero. Check the result in the terminal (`N/A`), JSON (`null`), and history (a gap). For PCIe or HCCS changes, check the [link units and sampling rules](README.md#pcie-ecc-and-hccs) before changing a conversion.
- **Terminal layout:** Change what a device card measures or draws in `src/device_card.c`. Change what fits on the whole screen in `src/interface_layout_selection.c`, so card fit and placement use the same space budget.
- **Verification:** Run `make test` for code changes. Run `make smoke` for live integration only on the [eight-device reference configuration](README.md#compatibility-and-limits), after confirming the host is clear for hardware checks. Observe existing workloads; leave them running and unchanged.
