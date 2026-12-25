# Configuração do e-mail de recuperação — Kamba Eng. Constr. Manut.

O callback web suporta convites e recuperação. Para que a recuperação funcione entre a aplicação Android e o navegador sem depender de um verificador PKCE guardado no dispositivo original, o modelo de e-mail **Reset Password** do Supabase deve usar o token hash directamente.

No Supabase Dashboard:
1. Abrir **Authentication → Email Templates → Reset Password**.
2. Substituir o conteúdo do modelo por:

\`\`\`html
<h2>Redefinir palavra-passe</h2>
<p>Foi solicitado um link para definir uma nova palavra-passe da sua conta Kamba Eng. Constr. Manut.</p>
<p>
  <a href="{{ .RedirectTo }}?token_hash={{ .TokenHash }}&type=recovery">
    Definir nova palavra-passe
  </a>
</p>
<p>Se não solicitou esta alteração, ignore esta mensagem.</p>
\`\`\`

3. Guardar o modelo.

A aplicação pede a recuperação com o redireccionamento HTTPS:
\`https://kambagro.github.io/kamba-engenharia-auth/\`

O callback valida \`token_hash\` com \`verifyOtp({ type: 'recovery' })\`, depois permite actualizar a palavra-passe. O token é de uso único. Se o e-mail for inspeccionado automaticamente por um scanner, o utilizador deverá solicitar uma nova mensagem antes de tentar novamente.

**Não alterar o modelo de convite** nesta operação. O fluxo de convite existente deve continuar a usar \`type=invite\` e o mesmo callback.
