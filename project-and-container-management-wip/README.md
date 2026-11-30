Docker Compose is better than the docker CLI but it is still quite limited. Security updates, backups, easily adding services, network and port checking - not to mention devops are not supported.

Best solution I have found for this so far is [komodo](https://komo.do/).
- Written in rust and typescript.
- Supports github webook / repo integrations.
- Highly customizable deployment logic.
- scheduling
- For the future: can add multiple servers, includes some docker swarm functionality
- server recourse usage metrics
- what is it missing? Automatic security scanning for your containers.
