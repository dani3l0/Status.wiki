## Requirements

To run Status you need to have a **Linux machine** with `python3` and `python3-pip`. App is aimed to be lightweight, so weak **hardware is not a limitation**.

On x64 devices app will use **~30MB of physical memory** and literally no CPU power.


## How to run

It's easy, but I'm working to make it even easier.

Here are the instructions. You can copy-paste them into terminal.

```
# Clone the repo
git clone https://github.com/dani3l0/Status && cd Status

# Install required modules
pip3 install -r requirements.txt

# Run Status!
python3 status.py
```

App should be now available on [localhost:9090](http://localhost:9090).

## Tips

- Status creates its config in a directory you are currently working in
- Use `--no-config` to skip config creation
- Check `--help` for more detailed information
