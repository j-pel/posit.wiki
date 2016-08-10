One of the pillars of POSit is the ability to use small computers such as Raspberry pi or c.h.i.p. Those small boards are often single processors, so the Erlang BEAM machine will complain: Non-SMP VMAborted

MIX_ENV=prod iex --erl "-smp enable" -S mix

ELIXIR_ERL_OPTIONS="-smp enable" mix test