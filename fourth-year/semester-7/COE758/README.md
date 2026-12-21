# COE758: Digital Systems Engineering

How a computer's memory subsystem and I/O fit together: cache design and performance, virtual memory (TLB, page tables), hard disk drives and page faults, video output (graphics and character mode), and buses, bus arbitration and DMA.

## In this folder

- [cheat-sheet.pdf](cheat-sheet.pdf): a nine-page reference sheet in final-exam order. Every formula with short notes on when to use it, block diagrams, and a list of common traps for each section.
- [arbitration-diagrams.png](arbitration-diagrams.png): one-page picture of the bus arbitration schemes (daisy chain, parallel, distributed) with what each component does.
- [practice/](practice): original practice problems in the course's exam format, with new numbers. Problems only — no solutions.

## Practice

| File | What it covers |
|---|---|
| [problem-bank.pdf](practice/problem-bank.pdf) | 42 pages. Part A: cache design, cache verification tables, virtual memory sizing. Part B: memory buses, VM + cache interaction, hard disk, video, arbitration and DMA (three sets each) |
| [mock-final-1.pdf](practice/mock-final-1.pdf) | A full practice final, all five sections |
| [mock-final-2.pdf](practice/mock-final-2.pdf) | A second full practice final with different numbers |

## Topics

1. Memory subsystem buses: pin counts, bus types, control signals, bandwidth and DDR
2. Virtual memory and cache: page-table sizing, address translation, TLB and NRU replacement, write back
3. Hard disk: capacity, page read/write time, page-fault penalty
4. Video: sync frequencies, video clock, Video RAM, character mode (Character RAM and Text RAM)
5. Bus arbitration and DMA: daisy chain vs parallel, BR/BG handshake, DMA modes, serial vs parallel links (PATA, SATA, SCSI, SAS)
