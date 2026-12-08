We provide executable files for QuBIS and LS-QBF. The remaining solvers are available via the following links:
DepQBF 6.03:      https://lonsing.github.io/depqbf/
Qute:                   https://github.com/fslivovsky/qute
miniQU:               https://github.com/fslivovsky/miniQU
CAQE 4.0.1:         https://github.com/ltentrup/caqe
Pedant:                https://github.com/fslivovsky/pedant-solver
DynQBF 1.1.1:     https://github.com/gcharwat/dynqbf
RAReQS 1.1:        https://sat.inesc-id.pt/~mikolas/sw/areqs/
QBSL-SAT:           https://git.sr.ht/~adamliscak/qbsl-sat
WalkQSAT:          https://github.com/rowleya/WalkQSAT


Command to run the executable file:
QuBIS:           ./QuBIS [input file]
LS-QBF：       ./LS-QBF [input file] -seed [seed]

For example:    
./LS-QBF add20y.sat.qdimacs -seed 1

The default solving time is 1200 seconds. When running competition and FV benchmarks, there may be delays in exiting. Please use the runsolver0 control program; its execution command is:

./runsolver0 --timestamp --use-pty -o [output file] -C 1200 ./LS-QBF add20y.sat.qdimacs -seed [seed]


