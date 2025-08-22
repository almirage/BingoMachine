<script lang="ts">
	import type { PageProps } from './$types';
    import Button, { Label } from '@smui/button';
    import DataTable, { Head, Body, Row, Cell } from '@smui/data-table';

    let clickCount = 0;
    let numbers = $state([]);
    const allNumbers = Array.from({ length: 75 }, (_, index) => index + 1);
    const lottery = (ns: number[]): number => {
        if (ns.length == allNumbers.length) return 0;
        for (;;) {
            const index = Math.floor(Math.random() * allNumbers.length);
            const num = allNumbers[index];
            if (ns.includes(num)) continue;
            return num;
        }
        return 0;
    };
    let thisTime = $state(0);
    const onLottery = () => {
        thisTime = lottery(numbers);
        if (thisTime == 0) return;
        numbers.unshift(thisTime);
    };
    const onReset = () => {
        numbers = [];
        thisTime = 0;
    }
</script>
<svelte:head>
<style>
	.yet-number {
		color: #ccc !important;
	}
    .already-number {
        font-weight: bold !important;
    }
    .lottery-button {
        font-size: 20px;
        padding: 1em;
    }
    .current-number {
        background-color: #fce;
    }
    .lottery-button-box {
        text-align: center;
    }
</style>
</svelte:head>

<link rel="stylesheet" href="node_modules/svelte-material-ui/bare.css" />

<h1>★★　BINGO　★★</h1>

<div class="lottery-button-box">
    <Button onclick={onLottery} variant="raised">
        <Label class="lottery-button">抽選</Label>
    </Button>
</div>

<p style="font-size: 80px; text-align: center;">{thisTime}</p>

<DataTable table$aria-label="Lottery results" style="max-width: 100%;">
  <Body>
{#each Array(8) as _, i}
    <Row>
    {#each Array(10) as _, j}
        <Cell numeric class="
            {numbers.includes(i * 10 + j + 1) ? 'already-number' : 'yet-number'}
            {thisTime == i * 10 + j + 1 ? 'current-number' : ''}
            "
        >{i * 10 + j + 1}</Cell>
    {/each}
    </Row>
{/each}
  </Body>
</DataTable>

<ul>
{#each numbers as _, i}
  <li>{numbers.length - i}回目 {numbers[i]}</li>
{/each}
</ul>

<div>
    <Button onclick={onReset} variant="raised">
    <Label>リセット</Label>
    </Button>
</div>

