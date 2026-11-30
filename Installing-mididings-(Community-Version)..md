### Installing mididings

Installing mididings should be straightforward, provided that the required dependencies are installed on the host running the API.

#### System dependencies

Install the following dependencies according to the backend you intend to use.

- **ALSA backend**
  ```bash
  sudo apt install libasound2-dev
  ```

- **JACK backend**
  ```bash
  sudo apt install libjack-jackd2-dev
  ```

- **Boost**
  ```bash
  sudo apt install libboost-all-dev
  ```

- **Build tools**
  ```bash
  sudo apt install cmake pkg-config
  ```

#### Python environment

Since mididings requires Python 3, we **strongly recommend** using a virtual environment and installing the required Python packages with `pip`.

A virtual environment keeps Python dependencies isolated in its own directory, avoiding unnecessary changes to the host system's Python installation.

Install the required Python tools:

```bash
sudo apt install python3-venv python3-pip
```

#### Create a virtual environment

```bash
python3 -m venv mididings_venv
```

#### Activate the virtual environment

```bash
source mididings_venv/bin/activate
```

#### Install mididings

```bash
pip install mididings
```

#### Verify the installation

Run the following command:

```bash
mididings --version
```

The output should look similar to this:

```text
mididings 20260601, using Python 3.XX.XX
```