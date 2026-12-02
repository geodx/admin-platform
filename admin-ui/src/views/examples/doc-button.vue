<script lang="ts" setup>
import { openWindow } from '@/utils/window';

import { Button } from '@/plugins/vben-ui/shadcn-ui';
import { ADMIN_DOC_URL } from '@/constants/admin';
import { $t } from '@/plugins/locale';

defineProps<{ path: string }>();

function handleClick() {
  // 组件专属文档完善前，统一打开项目文档首页。
  openWindow(ADMIN_DOC_URL);
}
</script>

<template>
  <Button @click="handleClick">{{ $t('ui.widgets.document') }}</Button>
</template>
