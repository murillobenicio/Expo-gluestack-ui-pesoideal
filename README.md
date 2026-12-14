# Estimativa de peso com gluestack UI

Exercício de formulário mobile que aplica duas fórmulas à altura informada, conforme a opção selecionada na tela.

## Compatibilidade

**🟡 Depende de cliente compatível.** Expo SDK 49 (`~49.0.15` no manifesto e `49.0.17` no lockfile), React Native `0.72.6`, React `18.2.0`. A CLI vem com o pacote `expo`. O React Native do lockfile declara Node.js `>=16`; esse requisito mínimo não garante compatibilidade com todas as versões posteriores do Node.

`App.js` importa `@gluestack-ui/config`, presente no lockfile como dependência transitiva na versão 1.0.3. Uma resolução nova pode alterar esse comportamento. A função isolada devolveu `66KG` para altura 1,70 e a opção inicialmente desmarcada. O campo de peso não participa do cálculo.

## Como executar em uma cópia local

```bash
git clone https://github.com/murillobenicio/Expo-gluestack-ui-pesoideal.git
cd Expo-gluestack-ui-pesoideal
npm ci --legacy-peer-deps
npx expo install --check
npx expo-doctor@latest
npx expo start --clear
```

Use o Expo Go correspondente ao SDK 49 em um Android físico ou emulador, se o binário estiver disponível. Com o emulador aberto, pressione `a` no terminal. Para iOS, a versão histórica pode ser usada no simulador em macOS. Em iPhone físico, esses SDKs exigem um build próprio compatível ou a atualização do projeto. [Versões do Expo Go](https://expo.dev/go)

Preserve o lockfile para reproduzir o projeto. Ao modernizar, declare a configuração do gluestack como dependência direta e teste as duas opções do formulário.

**Verificação de dezembro de 2026.** A instalação com Node.js 22.22.1 e npm 9.2.0 foi interrompida pela indisponibilidade de DNS para o registro npm no ambiente da auditoria. A inicialização do Metro e a execução em dispositivo permanecem sem confirmação.
