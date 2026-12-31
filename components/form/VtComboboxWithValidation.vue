<template>
	<v-combobox
		v-model="innerValue"
		:error="errorI"
		:messages="(errorsI ?? []).map(l => l.$message)"
		:item-title="itemTitle"
		:items="innerItems"
		:menu-props="innerProps"
		hide-details="auto"
		:readonly="readonly"
		:disabled="disabled"
		:clearable="(!readonly ? (clearable ? 'clearable' : false) : false)"
		:variant="variantOverride ? variantOverride : readonly ? 'underlined' : 'filled'"
		:label="labelI($attrs.label)"
		density="compact"
		@update:modelValue="update"
		v-bind="attrsI($attrs)"
	/>
</template>

<script>
import { onMounted, ref, watch } from 'vue';

import { useBaseControlEditComponent } from '@thzero/library_client_vue3/components/baseControlEdit';
import { useBaseControlEditProps } from '@thzero/library_client_vue3/components/baseControlEditProps';
import { useVuetifyComboboxInputProps } from '@thzero/library_client_vue3_vuetify3/components/form/inputComboboxProps';
import { useVuetifyInputProps } from '@thzero/library_client_vue3_vuetify3/components/form/inputProps';

export default {
	name: 'VtComboboxWithValidation',
	inheritAttrs: false,
	props: {
		...useBaseControlEditProps,
		...useVuetifyInputProps,
		...useVuetifyComboboxInputProps
	},
	emits: [ 'update:modelValue' ],
	setup (props, context) {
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
			isSaving,
			serverErrors,
			setErrors,
			convertValue,
			errorI,
			errorsI,
			attrsI,
			labelI,
			hideDetails,
			innerValue,
			initValue,
			innerValueUpdate
		} = useBaseControlEditComponent(props, context, {
			vidOverride: props.vidOverride
		});

		const innerProps = ref({ zIndex: 9000 });
		const innerItems = ref([]);

		// a picked object item comes back whole, typed text as a string
		const text = (value) => {
			if (value && (typeof value === 'object'))
				value = value[props.itemTitle];
			return (typeof value === 'string') ? value : '';
		};
		const update = (value) => {
			innerValueUpdate(text(value));
		};

		onMounted(async () => {
			if (props.items)
				innerItems.value = props.items;
			initValue(props.modelValue);
		});

		watch(() => props.items,
			(value) => {
				innerItems.value = value ?? [];
			}
		);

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
			isSaving,
			serverErrors,
			setErrors,
			convertValue,
			errorI,
			errorsI,
			attrsI,
			labelI,
			hideDetails,
			innerValue,
			initValue,
			innerValueUpdate,
			innerProps,
			innerItems,
			text,
			update
		};
	}
};
</script>

<style scoped>
</style>
