<a href="https://github.com/ExponentiallyDigital/cfg-pia-wg/releases" target="_blank" rel="noopener noreferrer"><img src="https://visitor-badge.laobi.icu/badge?page_id=ExponentiallyDigital.ExponentiallyDigital" alt="Visitor Count"></a>

## Principles

- [Software isn't limited by our senses, only by our imagination](https://www.exponentiallydigital.com/monash-university/).

- AI can be like [Sauron](https://en.wikipedia.org/wiki/Sauron), "[the great deceiver](https://www.youtube.com/watch?v=eG7LbjrQq4o)": AI-assisted coding still needs the human element to decide scope, maintain direction, and ensure ongoing goal alignment. Think of it like the captain of a ship and the ship's engine; neither works without the other.

- [Nothing is hard unless you think it so](https://www.exponentiallydigital.com/everything-is-difficult-if-you-think-of-it-that-way/).

## Multidisciplinary purpose

- End-to-end engineering of open-source VPN control for ASUS routers, from Play and App Store apps to self-healing watchdog, with 90%+ test coverage, signed SLSA builds and quality beyond most COTS.
- Acquisition of learning and improvement insights by unlocking Agile Jira data.
- Engineering analysis of full Windows 11 crash dumps with scripted tooling and instrumentation.
- Jira API access methods and advanced enterprise/organisation data analysis techniques.

## Select projects

1. **[cfg-pia-wg](https://github.com/ExponentiallyDigital/cfg-pia-wg)** Android and iOS privacy and security app for ASUS routers, with PIA WireGuard VPNs. Assign each device to a VPN; on stock firmware, a kill switch keeps it off the internet if its tunnel drops. A self-healing watchdog on the router rebuilds dead configs and emails you. Also generates PIA conf files for any WireGuard client. GPL v3.

2. Generate enterprise-to-portfolio metrics from inaccessible Jira/project data to analyse, report, and resolve spillover (incomplete planned work), leading to significant improvements in delivery predictability:
   - see blog post **[Mastering Agile spillover – analysis and strategic solutions](https://www.exponentiallydigital.com/mastering-agile-spillover-analysis-and-strategic-solutions)**
   - repo **[jira-spillover-get](https://github.com/ExponentiallyDigital/jira-spillover-get)** – extracts incomplete sprint work
   - repo **[jira-spillover-chart](https://github.com/ExponentiallyDigital/jira-spillover-chart)** – visualises delivery patterns

3. Tools to analyse computer system instability/crashes, including
   - **[ddr5-aio-analysis.ps1](https://github.com/ExponentiallyDigital/ddr5-aio-analysis)** facilitates physical RAM address exclusion by pulling potential corrupted-memory addresses from select full Windows dump files associated with specific bug checks, then cross-references and correlates these physical addresses, flagging both identical matches and adjacent near misses across multiple dump files for eight targeted crash codes:
      | 0x1a       | MEMORY_MANAGEMENT                   |
      | :--------: | :---------------------------------- |
      | 0x7e       | SYSTEM_THREAD_EXCEPTION_NOT_HANDLED |
      | 0xa        | IRQL_NOT_LESS_OR_EQUAL              |
      | 0x3b       | SYSTEM_SERVICE_EXCEPTION            |
      | 0x139      | KERNEL_SECURITY_CHECK_FAILURE       |
      | 0xef       | CRITICAL_PROCESS_DIED               |
      | 0xc000021a | WINLOGON_FATAL_ERROR                |
      | 0x18b      | SECURE_KERNEL_ERROR                 |
    
   - **[crash_analysis](https://github.com/ExponentiallyDigital/crash_analysis)** an assortment of PowerShell and Python tools to analyse and assist with troubleshooting system crashes - uptime applet with alarm, windebug automated dump extraction, hunt for ghost scheduled tasks and services, hunt for installed ASUS drivers, driver verifier set-up frontend, handle leak reporting with capture and analysis, poolmon snapshot analysis, and monitor system state to correlate with secure kernel crashes.

## Side hustle(s)

- Local AI via Ollama/LM Studio, MCP, claw etc.
- Computer systems performance tuning.
- Raspberry Pi dev.
- MMO/FPS online gaming and its intersection with social capital.
- Image sorting by human perception of colour and light using perceptual spaces (HSL, CIELAB, CIECAM02) with tools like PIL, OpenCV, scikit-image, colorspacious, TensorFlow, PyTorch.

## GitHub stats

<p align="center">
  <a href="https://www.exponentiallydigital.com">
    <img src="https://raw.githubusercontent.com/ExponentiallyDigital/ExponentiallyDigital/main/profile/top-langs.svg" />
  </a>
</p>

<p align="center">
  <a href="https://exponentiallydigital.com">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=exponentiallydigital&theme=midnight-purple&date_format=j%20M%5B%20Y%5D&mode=weekly" />
  </a>
</p>

## Contact

[exponentiallydigital.com](https://www.exponentiallydigital.com)
```
