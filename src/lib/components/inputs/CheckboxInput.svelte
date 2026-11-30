<script lang="ts" module>
    import type { Snippet } from 'svelte';
    import type { ClassValue } from 'svelte/elements';
    import { Checkbox } from '../basic';
    import type { InputProps } from './Input.svelte';
    import FormIssues from './issues/FormIssues.svelte';

    export type CheckboxInputProps = Omit<InputProps<boolean>, 'label'> & {
        class?: ClassValue;
        buttonClass?: ClassValue;
        label: string | Snippet;
        description?: string;
        onclick?: () => void;
    };
</script>

<script lang="ts">
    let {
        class: clazz = '',
        buttonClass,
        label,
        description,
        onclick,
        disabled,
        field
    }: CheckboxInputProps = $props();

    const { set, issues, value } = $derived(field);

    const checked = $derived(value());
</script>

<div class={['flex flex-col', clazz]}>
    <button
        type="button"
        {disabled}
        onclick={onclick ||
            (() => {
                set(!checked);
            })}
        class={['flex flex-row items-center gap-2', disabled && 'opacity-80', buttonClass]}
    >
        <Checkbox {checked} />
        {#if typeof label === 'function'}
            {@render label()}
        {:else}
            {label}
        {/if}
    </button>
    <input class="hidden" {...field.as('checkbox')} />
    {#if description}
        <p class="text-surface-700-300">{description}</p>
    {/if}
    <FormIssues issues={issues?.()} />
</div>
