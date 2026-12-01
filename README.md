# Tiny Checkers

An original English draughts engine for Python 3.13 and the Make.fun tiny-checkers event. It takes positions and legal moves from the match environment and sends one legal move per request.

The search uses 64-bit boards, iterative deepening, alpha-beta pruning and a transposition table. It searches compulsory captures to a quiet position, handles crowning and both draw limits, and uses a fixed node budget per decision. The evaluation weighs material, king activity, central control, advancement and endgame pressure.

`main.py` is a self-contained Make.fun packed entrypoint. It uses the Python standard library and reads no companion files. The engine needs only `MAKEFUN_ENV_URL` and does not call any model or external service.
