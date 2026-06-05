# Running code on your computer

You will need the library to work:

If you need changes that are already in the Git repository but have not yet been published to PyPI, install the library directly from GitHub:

```bash
pip install git+https://github.com/rootfabric/secontrol.git
```

For local development, clone the repository and install it in editable mode so your local code changes are used immediately:

```bash
git clone https://github.com/rootfabric/secontrol.git
cd secontrol
pip install -e .
```

### Environment variables
Variables can be defined in the `.env` file in the root of the project or system.
Variable values must be obtained in the personal account on the page https://www.outenemy.ru/se/

| Variable         | Purpose                                               |
| ---------------- | ----------------------------------------------------- |
| `REDIS_USERNAME` | Username for authorization.                           |
| `REDIS_PASSWORD` | Password for connection.                              |


Quick code to check operation:
```python
from secontrol.common import prepare_grid

#First player's grid
grid = prepare_grid()
#Devices on the grid
print(", ".join((d.name or f"{d.device_type}:{d.device_id}") for d in grid.devices.values()) or "(no devices)")

```


## Examples

Ready-made scripts are located in the [`examples`](https://github.com/rootfabric/secontrol/tree/main/examples/examples_direct_connect) directory.

