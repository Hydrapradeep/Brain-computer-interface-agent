# Brain-computer-interface-agent
Brain-computer interface agent: EEG → attention, stress and fatigue decoders → Claude decides → safety gate approves. 11 agents on an async message bus.
# Brain Agent

A brain-computer interface agent: EEG signals in, autonomous decisions out.

It decodes **attention, stress and fatigue** from EEG against your personal baseline, lets **Claude** decide what to do (break, focus mode, breathing exercise, drowsiness alert), and passes every action through a **safety gate**. 11 agents communicate over an async message bus.

## live demo ; https://claude.ai/artifact/BMjF4QzV1i6vk1yRH3e4GS


## Pipeline

EEG acquisition → signal cleaning → feature extraction → attention / stress / fatigue decoders → decision agent (rules or Claude) → safety and consent → task executor, with a logger recording every message.

## Quick start

```bash
git clone https://github.com/Hydrapradeep/brain-agent.git
cd brain-agent
pip install -r requirements.txt

python main.py                 # simulated EEG
python main.py --fake-llm      # LLM wiring, no API key needed
```

Use Claude: `export ANTHROPIC_API_KEY=your_key`, then `python main.py`.

Real headset (Muse 2 / OpenBCI via BrainFlow): `python main.py --source muse2`

## Status

Tested on simulated EEG and BrainFlow's synthetic board. Not yet validated on a real headset. Not a medical device.

## Built with

Python, asyncio, NumPy, SciPy, BrainFlow, Claude API

## License

MIT
