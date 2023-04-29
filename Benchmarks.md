# Benchmarking PyWavers

The plan is to expand these benchmarks a lot. Similarly to the goal for testing, ideally the benchmarks will cover all areas of the project.

Also, the tables in the current version of this document will be replaced with markdown tables in the near future.

The quickstart Genspeech dataset referred to in these images can be downloaded from [here](https://github.com/QxLabIreland/datasets).
Some information on the data:

1. Durations are between approximately 5s and 14s.
2. They contain a single (mono) channel.
3. They are sampled at 16KHz in PCM_16 format.

PyWavers is compared against SoundFile, ScipyIO and TorchAudio.

The code to benchmark PyWavers can be [found here for now](https://github.com/jmg049/PyWavers-Benchmarks). This will be properly managed in future.

![Screenshot from 2023-04-29 15-14-51](https://user-images.githubusercontent.com/121042936/235310070-25d31b78-1828-42cb-92aa-787d7766632d.png)
** Reading => ** It is clear from the above table that PyWavers is not a winner. There is a significant difference, $~98ms$, between PyWavers and the fastest, Scipy. The performance difference is likely a combination of issues, rather than one thing. The way in which PyO3 is used can probably be improved. The Ndarray crate likely has an overhead, which is discussed more over on the [Wavers wiki](https://github.com/jmg049/wavers/wiki/Benchmarks). This is good, as it means there's room for improvement.

![Screenshot from 2023-04-29 15-15-09](https://user-images.githubusercontent.com/121042936/235310088-92301001-5131-43d6-a8f7-8fe9ff309708.png)
One measure where Wavers actually performs the best is in terms of the max memory allocated. Wavers narrowly beats SoundFile with a max memory allocated of $8.35Mib$. PyWavers, SoundFile and Scipy significantly outperform TorchAudio in terms of memory allocations.

The two tables below are the same benchmarks except the wav files are decoded into Floats. 
![Screenshot from 2023-04-29 15-15-21](https://user-images.githubusercontent.com/121042936/235310097-396b1f32-e6ed-445f-b6a4-20a7e39171c5.png)
![Screenshot from 2023-04-29 15-15-28](https://user-images.githubusercontent.com/121042936/235310102-ed177dd9-459d-4561-94a5-31cedaf0df5d.png)

# TODO
Writing

Varying Sample Rates

Two Channels