# Misa source preserved for Caro

Each archive is a complete tracked source tree from yusukekuny-spec/Misa on 2026-12-27. SOURCES lists the archive stem, original commit and Git tree ID. These copies require no Misa checkout or network access to extract.

- **objects** is the 0.1.14 general object baseline. Start here for intake, planning, graph generation, Blender cleanup and Godot checks.
- **projection** preserves the development comparison for projection, normal recovery and AMD planning.
- **main** is 0.1.18 at capture time. Consult it for later fixes and documentation. Its character workflow is outside Caro's scope.

From this directory, restore to a fresh temporary directory on Linux:

```bash
set -e
sha256sum -c SHA256SUMS
dest=$(mktemp -d)
echo "$dest"
tar -xzf objects.tar.gz -C "$dest"
cd "$dest"
python3 misa.py --version
python3 tests/run_tests.py misa.py test_3d.py test_graph.py test_planner.py test_update.py
```

Treat these as historical sources. Keep the Misa updater, launchers and data locations isolated from Caro. No external model weights, installed runtimes, local user data or Git history are included. No standalone license file was present in the three trees. Preserve embedded notices and review third-party licenses before distribution.
