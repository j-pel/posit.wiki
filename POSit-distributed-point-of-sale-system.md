One of the pillars of POSit is the ability to use small computers such as Raspberry pi or c.h.i.p. Many of them  have single ARM processors, so a default Erlang BEAM machine will complain: "Non-SMP VMAborted"

To overcome this, use the following command switch:

MIX_ENV=prod iex --erl "-smp enable" -S mix

ELIXIR_ERL_OPTIONS="-smp enable" mix test