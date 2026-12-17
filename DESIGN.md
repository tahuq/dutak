# dutak design notes

These design notes explain why dutak keeps its date trace report sorted, small and free of runtime dependencies.

Goal: date trace for image metadata. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- EXIF orientation means stored pixels may be rotated relative to display, so this case is handled explicitly.
