One of the pillars of POSit is the ability to use small computers such as Raspberry pi or the US$9 CHIP to form a distributed and decentralized network of cheap machines around one or multiple shops. Those machines will be responsible of keeping data and to retrieve data from fixed or mobile devices.

In order to prepare a CHIP to run POSit, flash a Debian release on the CHIP and then install Elixir following the default instructions.
Install the following:

    sudo apt-get install build-essential git

Clone this repository. Then go to posit main directory and run:

    mix deps.get
    mix deps.compile
    mix test 

Elixir is expecting utf8, so a tweak may be needed:

    sudo apt-get install locales
    sudo dpkg-reconfigure locales

Select the desired utf8 variant from the locales list and then logout and login again.

Usually, those small computers have single core ARM processors, so a default Erlang BEAM machine will complain with: "Non-SMP VMAborted". To overcome this, use the following command switch:

    MIX_ENV=prod iex --erl "-smp enable" -S mix

Or for launching the test suite:
    ELIXIR_ERL_OPTIONS="-smp enable" mix test

    sudo apt-get install 