# Primary Functional Requirements

## FR-1: Upload Files

**Description**: Permitir que usuários façam upload de arquivos de qualquer tipo e até 10 GB, via upload simples ou upload retomável.

**Sub-requirements**:

* Upload simples para arquivos pequenos.
* Upload retomável para arquivos grandes ou com risco de interrupção.
* Divisão do arquivo em blocos, compressão e encriptação.
* Envio de blocos para armazenamento em nuvem.

**Acceptance Criteria**:

* Usuário consegue enviar arquivos de até 10 GB.
* Upload retomável funciona após interrupção de rede.
* Arquivo armazenado de forma íntegra na nuvem.
* Metadados do arquivo são registrados corretamente.

---

## FR-2: Download Files

**Description**: Permitir que usuários baixem arquivos previamente armazenados.

**Sub-requirements**:

* Download de blocos a partir do storage.
* Reconstrução do arquivo com base nos blocos.
* Verificação de integridade.

**Acceptance Criteria**:

* Usuário consegue baixar qualquer arquivo previamente enviado.
* O arquivo baixado é reconstruído corretamente.
* O tempo de resposta é adequado a arquivos grandes.

---

## FR-3: File Synchronization Across Devices

**Description**: Sincronizar automaticamente arquivos entre múltiplos dispositivos do mesmo usuário.

**Sub-requirements**:

* Detecção de alterações em arquivos.
* Sincronização automática de blocos alterados (delta sync).
* Resolver conflitos de versão entre dispositivos.

**Acceptance Criteria**:

* Alterações realizadas em um dispositivo aparecem nos demais.
* Apenas blocos modificados são sincronizados.
* Conflitos produzem duas versões conforme política do sistema.

---

## FR-4: File Versioning

**Description**: Manter histórico de versões de arquivos para permitir revisões e recuperação.

**Sub-requirements**:

* Persistir múltiplas versões de um arquivo.
* Consultar versões anteriores.
* Reconstruir versão específica com blocos corretos.

**Acceptance Criteria**:

* Usuário consegue ver todas as versões disponíveis.
* Usuário consegue restaurar versões anteriores.
* Versões seguem política de retenção definida.

---

## FR-5: File Sharing

**Description**: Permitir que usuários compartilhem arquivos com terceiros com diferentes permissões.

**Sub-requirements**:

* Definir permissões de acesso (leitura, edição).
* Gerar notificações de compartilhamento.
* Atualizar metadados de compartilhamento.

**Acceptance Criteria**:

* Usuários conseguem compartilhar arquivos com outros usuários.
* Permissões são aplicadas corretamente.
* Usuário destinatário recebe notificação e tem acesso imediato.

---

## FR-6: Notifications

**Description**: Enviar notificações para usuários sobre alterações, uploads, deleções e compartilhamentos.

**Sub-requirements**:

* Publicar eventos de alteração.
* Notificar clientes via long polling.
* Armazenar notificações para clientes offline.

**Acceptance Criteria**:

* Usuários recebem notificações quando arquivos são modificados.
* Clientes offline recebem atualizações ao reconectar.
* Sistema garante entrega única por evento.

---
