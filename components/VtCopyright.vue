<template>
	<span v-if="modelValue !== null">
		© <span v-if="hasCopyright">{{ copyright }}</span>
		<br
			v-if="$vuetify.display.xs"
		>
		<a
			v-if="hasAuthor && safeUrl(authorUrl)"
			class="ml-1"
			target="_blank"
			rel="noopener noreferrer"
			:href="safeUrl(authorUrl)"
		>{{ author }}</a>
		<span
			v-else-if="hasAuthor"
			class="ml-1"
		>{{ author }}</span>
	</span>
</template>

<script>
import LibraryClientVueUtility from '@thzero/library_client_vue3/utility/index';

import { useBaseCopyrightComponent } from '@thzero/library_client_vue3/components/baseCopyright';

export default {
	name: 'VtCopyright',
	props: {
		modelValue: {
			type: Object,
			default: null
		}
	},
	setup(props, context) {
		const {
			correlationId,
			error,
			hasFailed,
			hasSucceeded,
			initialize,
			logger,
			noBreakingSpaces,
			notImplementedError,
			success,
			successResponse,
			author,
			authorUrl,
			copyright,
			hasAuthor,
			hasAuthorUrl,
			hasCopyright
		} = useBaseCopyrightComponent(props, context);

		return {
			correlationId,
			error,
			hasFailed,
			hasSucceeded,
			initialize,
			logger,
			noBreakingSpaces,
			notImplementedError,
			success,
			successResponse,
			author,
			authorUrl,
			copyright,
			hasAuthor,
			hasAuthorUrl,
			hasCopyright,
			safeUrl: LibraryClientVueUtility.safeUrl
		};
	}
};
</script>

<style scoped>
</style>
