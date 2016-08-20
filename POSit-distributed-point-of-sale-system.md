One of the pillars of POSit is the ability to use small computers such as Raspberry pi or the US$9 CHIP.
Usually, those computers have single core ARM processors, so a default Erlang BEAM machine will complain with: "Non-SMP VMAborted"

To overcome this, use the following command switch:

    MIX_ENV=prod iex --erl "-smp enable" -S mix

    ELIXIR_ERL_OPTIONS="-smp enable" mix test

In order to prepare a CHIP to run POSit, flash a Debian release on the CHIP and then install Elixir.

Install the following:
    sudo apt-get install build-essential git

Clone this repository.

Elixir is expecting utf8, so a tweak may be needed:
    sudo apt-get install locales
    sudo dpkg-reconfigure locales
Select the desired utf8 variant from the locales list and then logout and login again.
       

    sudo apt-get install 