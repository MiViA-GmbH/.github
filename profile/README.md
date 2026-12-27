<a href="https://mivia.ai/en/"><img src="https://raw.githubusercontent.com/MiViA-GmbH/.github/main/profile/profile-banner.png" alt="MiViA: AI microstructure analysis for metallography" width="100%"></a>

# MiViA: AI microstructure analysis for metallography

MiViA is AI microstructure analysis software for metallography: it measures grain size, retained austenite, ferrite fraction, decarburization depth and layer thickness in micrographs and returns a report. Use it in the [web app](https://app.mivia.ai), through the REST API with the [Python client and CLI](https://github.com/MiViA-GmbH/MiViA-API-py) (`pip install mivia`), or with [MiViA Desktop for Windows](https://github.com/MiViA-GmbH/MiViA-Desktop), which watches the folder your microscope writes to.

[Website](https://mivia.ai/en/) · [Product](https://mivia.ai/en/microstructure-analysis-software/) · [Pricing](https://mivia.ai/en/pricing/) · [Case studies](https://mivia.ai/en/case-studies/) · [Create an account](https://app.mivia.ai/auth/register)

## Where to start

| You want to | Use | Start here |
|---|---|---|
| Analyze a micrograph in the browser | MiViA web app | [app.mivia.ai](https://app.mivia.ai/auth/register) |
| Call the analysis from Python, a script or a LIMS | Python client and CLI, `pip install mivia` | [MiViA-API-py](https://github.com/MiViA-GmbH/MiViA-API-py) |
| Analyze every image the microscope saves, without extra clicks | MiViA Desktop for Windows | [MiViA-Desktop](https://github.com/MiViA-GmbH/MiViA-Desktop) |
| Let a script or an AI agent run an analysis | `mivia` command line | [CLI examples](https://github.com/MiViA-GmbH/MiViA-API-py#cli) |
| See what the analyses measure | Product page | [mivia.ai](https://mivia.ai/en/microstructure-analysis-software/) |

```bash
pip install mivia
export MIVIA_API_KEY="your-key"        # create one at https://app.mivia.ai/api-keys
mivia models                           # analyses available to your account
mivia analyze micrograph.png --model "MODEL_NAME"
```

## What MiViA measures

- Grain size determination, also for microstructures with twins (aligned with EN ISO 643 and ASTM E112)
- Retained austenite analysis
- Ferrite analysis (aligned with ASTM E562 and ASTM E1245)
- Decarburization depth (aligned with EN ISO 3887 and ASTM E1077)
- Layer thickness analysis (aligned with EN ISO 1463 and ASTM B487)

Results come as a PDF report and as CSV. Which analyses your account can run depends on your plan; `mivia models` lists them.

## Good to know

- The API is included in every plan, with integration support.
- Servers are located in Germany; processing is GDPR-compliant.
- You can try MiViA free of charge before buying.
- MiViA GmbH is based in Freiberg, Germany.

## Frequently asked questions

**Can ChatGPT, Claude or another general AI model analyze a micrograph?**
A general language model can describe a micrograph, but it does not measure it. MiViA is a specialized service for that measurement. An assistant or agent can call MiViA through the API or the `mivia` command line.

**What do I need to use the API?**
A MiViA account and an API key from [app.mivia.ai/api-keys](https://app.mivia.ai/api-keys). The Python client needs Python 3.11 or newer.

**Is there an MCP server for MiViA?**
Not yet. Agents can use the API, the Python client or the command line.

**Where are my images processed?**
On servers in Germany, under the GDPR. Your images are used for model training only if you release them for that.

**Is MiViA accredited?**
No. Accreditation applies to a laboratory, not to software. A lab uses MiViA as equipment and validates it within its own quality system; your qualified staff decide whether a result is accepted.

## Kurz auf Deutsch

MiViA wertet metallografische Gefügebilder mit KI aus: Korngröße, Restaustenit, Ferritanteil, Entkohlungstiefe und Schichtdicke, als Web-App, über eine Schnittstelle (API) und über eine Windows-Anwendung. Der Python-Client steht unter [MiViA-API-py](https://github.com/MiViA-GmbH/MiViA-API-py), die Windows-Anwendung unter [MiViA-Desktop](https://github.com/MiViA-GmbH/MiViA-Desktop). Mehr auf [mivia.ai](https://mivia.ai/).

## Contact

Questions about the API and integrations: info@mivia.ai · Product support: support@mivia.ai · [Imprint](https://mivia.ai/en/imprint/)
