# ADR-012 — POLÍTICA DE PRIVACIDADE, SANITIZAÇÃO E PUBLICAÇÃO (FASE P5)

## REGRA ARQUITETURAL
Artefatos publicados em repositórios externos (GitHub, GitHub Pages, Cloudflare Workers ou Hugging Face) devem conter exclusivamente documentação normativa, especificações públicas, código sanitizado e manifestos verificáveis por hash SHA-256.

## PADRÕES PROIBIDOS NA ZONA PÚBLICA
1. Caminhos absolutos locais de máquinas ou volumes privados (`<DRIVE>:/...`, `<LOCAL_WORKSPACE>/...`);
2. Endereços IP de rede local privada (`<RFC1918_PRIVATE_IP>`);
3. Gravações de voz real do operador ou dados biométricos (áudio bruto permanece privado; manifestos públicos usam apenas IDs opacos e hashes);
4. Credenciais, tokens, chaves de API, certificados ou bancos operacionais da propriedade rural.
