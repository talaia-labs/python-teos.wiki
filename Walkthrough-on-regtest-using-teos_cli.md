
We assume that you already have both `bitcoind` and `teosd` correctly running on regtest (Bitcoin's local test network).

In this walkthrough, we will create dummy ``commitment`` and ``penalty`` transactions that will be used to send an appointment to TEOS, and then cause a breach to observe the response.

Here we assume that `bitcoin-cli` is in your PATH folder; if not, you will have to adjust the commands accordingly to fully specify the path.

When you run the `teosd`, you will get in the shell (or in the logs if you started in *daemon* mode) a line like this:

```
16/07/2020 08:02:11 [Daemon] tower_id = 03ef3b8aaa7304f741880550a1c0ee9243d62569ffc168926b5989b17c8234149f
```

Your tower's id, of course, will look different. Make sure to take note of it as you will need it later. We will refer to it as `<tower_id>` in commands.

## Creating a new address and get some coins

We need to make sure that we have an address with some coins. We can generate a new address as follows:

```
bitcoin-cli getnewaddress
```

That will output a new address for you, for example `bcrt1qgkpsz5vwwjmxgkrjtz7rqm2pfp60vmwqzqlxve`. We will call this `<my_address>` from now on. In order to make sure that there the address contains spendable coins, we can run the following command (where you will replace the address with your own) that will cause bitcoind to mine 101 blocks:

```
bitcoin-cli generatetoaddress 101 <my_address>
```

We need to generate more than 100 blocks as freshly mined coins are only spendable after 100 blocks. We can check the available balance as follows:

```
bitcoin-cli getbalance
```

If you started with a fresh regtest instance of `bitcoind`, the output should be `50.00000000`. For this test, all it matters is that the balance is not 0.

## Create transaction 

Now it's time for the fun part. Get this Python script and save it as `create_txs.py` or whatever name you like.

``` python
import json
from time import sleep
from decimal import Decimal, getcontext
from bitcoinrpc.authproxy import AuthServiceProxy, JSONRPCException

getcontext().prec = 10


def setup_node(bitcoin_cli):
    # Check that the nodes is up and running (specially for circleci)
    while True:
        try:
            new_addr = bitcoin_cli.getnewaddress()
            break
        except JSONRPCException as e:
            if "Loading wallet..." in str(e):
                sleep(1)

    # This method will create a new address a mine bitcoin so the node can be used for testing
    bitcoin_cli.generatetoaddress(101, new_addr)


def create_commitment_tx(bitcoin_cli, utxo, destination=None, fee=Decimal(1 / pow(10, 5))):
    # We will set the recipient to ourselves is destination is None
    if destination is None:
        destination = utxo.get("address")

    commitment_tx_ins = {"txid": utxo.get("txid"), "vout": utxo.get("vout")}
    commitment_tx_outs = {destination: utxo.get("amount") - fee}

    raw_commitment_tx = bitcoin_cli.createrawtransaction([commitment_tx_ins], commitment_tx_outs)
    signed_commitment_tx = bitcoin_cli.signrawtransactionwithwallet(raw_commitment_tx)

    if not signed_commitment_tx.get("complete"):
        raise ValueError("Couldn't sign transaction. {}".format(signed_commitment_tx))

    return signed_commitment_tx.get("hex")


def create_penalty_tx(bitcoin_cli, decoded_commitment_tx, destination=None, fee=Decimal(1 / pow(10, 5))):
    # We will set the recipient to ourselves is destination is None
    if destination is None:
        destination = decoded_commitment_tx.get("vout")[0].get("scriptPubKey").get("addresses")[0]

    penalty_tx_ins = {"txid": decoded_commitment_tx.get("txid"), "vout": 0}
    penalty_tx_outs = {destination: decoded_commitment_tx.get("vout")[0].get("value") - fee}

    orphan_info = {
        "txid": decoded_commitment_tx.get("txid"),
        "scriptPubKey": decoded_commitment_tx.get("vout")[0].get("scriptPubKey").get("hex"),
        "vout": 0,
        "amount": decoded_commitment_tx.get("vout")[0].get("value"),
    }

    raw_penalty_tx = bitcoin_cli.createrawtransaction([penalty_tx_ins], penalty_tx_outs)
    signed_penalty_tx = bitcoin_cli.signrawtransactionwithwallet(raw_penalty_tx, [orphan_info])

    if not signed_penalty_tx.get("complete"):
        raise ValueError("Couldn't sign orphan transaction. {}".format(signed_penalty_tx))

    return signed_penalty_tx.get("hex")


def create_txs(bitcoin_cli):

    utxos = bitcoin_cli.listunspent()

    if len(utxos) == 0:
        raise ValueError("There're no UTXOs.")

    utxo = utxos.pop(0)
    while utxo.get("amount") < Decimal(2 / pow(10, 5)):
        utxo = utxos.pop(0)

    signed_commitment_tx = create_commitment_tx(bitcoin_cli, utxo)
    decoded_commitment_tx = bitcoin_cli.decoderawtransaction(signed_commitment_tx)

    signed_penalty_tx = create_penalty_tx(bitcoin_cli, decoded_commitment_tx)

    return signed_commitment_tx, decoded_commitment_tx.get("txid"), signed_penalty_tx


if __name__ == "__main__":
    rpc_user = "user"
    rpc_pass = "passwd"
    rpc_host = "localhost"
    rpc_port = 18443

    bitcoin_cli = AuthServiceProxy("http://%s:%s@%s:%d" % (rpc_user, rpc_pass, rpc_host, rpc_port))
    setup_node(bitcoin_cli)
    commitment_tx, commitment_txid, penalty_tx = create_txs(bitcoin_cli)

    appointment_data = {
        "tx_id": commitment_txid,
        "tx": penalty_tx,
        "to_self_delay": 20
    }

    with open('dummy_appointment_data.json', 'w') as fp:
        json.dump(appointment_data, fp)

    print("Appointment data (saved to dummy_appointment_data.json):")
    print(json.dumps(appointment_data))

    print("\nCommitment tx (to be used to trigger a breach):\n{}".format(commitment_tx))
```

Now install `python-bitcoinrpc` using pip:

```
pip install python-bitcoinrpc
```

And you should be good to go. Run the script and it will create the transaction for you.

```
python create_txs.py
```

The script will output to the shell the json of a valid appointment data, and the hex-encoded commitment transaction that can be used to simulate a breach:

```
Appointment data (saved to dummy_appointment_data.json):
{"tx_id": "a8871e1a03533d6bc5b96ffe9f22a850b134685ce51c5e97fdd20ee79215a07c", "tx": "020000000001017ca01592e70ed2fd975e1ce55c6834b150a8229ffe6fb9c56b3d53031a1e87a80000000000ffffffff0130ea052a01000000160014458301518e74b664587258bc306d414874f66dc002473044022001240cd80c3aef5a42059ded70b7e41534f1dc34a546ef63d81108b2c734e21802203d42adbdb9a3e14d32a24964fe21f7fd43644f696c0d3c46381b76dc661441f20121035dbe1504fc8bcad68eda6e44071b6167fc136abbc2a2464cbe9be68404af371f00000000", "to_self_delay": 20}

Commitment tx (to be used to trigger a breach):
020000000001010085082aca154c162bd1a4aca11df04068dd901dd4b587b092d312ecb5c249ec0000000000ffffffff0118ee052a01000000160014458301518e74b664587258bc306d414874f66dc0024730440220025062e578b12685f3f19a5451d2d88286ab74eb77696c1956c3de0b2d371247022075016410889469b64639702bd21b85b4e4d9354d6725b3c924180621fa6f47200121035dbe1504fc8bcad68eda6e44071b6167fc136abbc2a2464cbe9be68404af371f00000000
```

Of course, yours will look different.
The appointment data is also saved to `dummy_appointment_data.json` for convenience.

Take note of the commitment transaction (we'll call it `<commitment_tx>`).

## Interacting with TEOS 

If you made till here, congratulations, you're now ready to hire TEOS for your first appointment.

The commands for `teos-cli` in this section assume that you are on the root of the `python-teos` repository.

### Registering with the watchtower

Before you can hire the watchtower, you first need to register yourself with it. You can do it using teos-cli for this. First you might want to run the following command to see `teos_cli`'s documentation:

```
python -m cli.teos_cli help
```

In order to register yourself with the watchtower, run the following:

```
python -m cli.teos_cli register <tower_id>
```

replacing `<tower_id>` with the watchtower's instance id. The shell will confirm the successful registration.

If you're curious, you can also confirm that with the logs of `teosd` in `~/.teos/regtest/teos.log`.

### Adding the appointment

Run the following command to add the appointment we generated before (you might need to change the):

```
python -m cli.teos_cli add_appointment -f ./dummy_appointment_data.json
```

The `-f` flag specifies that the appointment is stored in the specified file; alternatively, you can remove the `-f` flag and pass the json-encoded appointment data directly in the shell. The output will be similar this:

```
16/07/2020 10:02:27 [Client] Sending appointment to the Eye of Satoshi
16/07/2020 10:02:27 [Client] Appointment accepted and signed by the Eye of Satoshi
16/07/2020 10:02:27 [Client] Remaining slots: 99
16/07/2020 10:02:27 [Client] Start block: 202
16/07/2020 10:02:27 [Client] Appointment saved at /home/user/.teos_cli/appointment_receipts/appointment-1594893747-a8871e1a03533d6bc5b96ffe9f22a850-25fb8a8fb35c410eabec1a567e66584a.json

```

If might be interesting to look inside the appointment receipt:

```
{"appointment": {"locator": "a8871e1a03533d6bc5b96ffe9f22a850", "encrypted_blob": "9c258f300879aa4bbb16354a1701df3db7e1787d20e7836adab8e530b1bdc39d62e06f8b4a2854a0e7c047523643d93396e43e79c435e423abc4af6e3d5b7066717cd3d76590a5040464301f36a1e76594c3133fed97eed2df9b36b34e39d23c29b6a65eb6602136ba4cb62ca8f4c65fcfca47fc98b44135e5d0788621ed7c50f6bf3661cbb1db0d141a9aea5df2be61fad69dfae76d96d5bb307689d73a259976d2f859bcd7845f27204151a42cf521ec591240a61959970865ae64a95fe592e84ba98f286b266cf28fcd6873633c", "to_self_delay": 20}, "start_block": 202, "signature": "rdkzs19k1mfp3uhyq693rmbcimwk3ggeod8wud7xm11rissydk3xc8k9wxgcugpcyfg1jk16d4xbabbt17xi8yysomzumzwxufztustb"}
```

Notice that the request is signed by the tower (and `teos_cli` does indeed verify that the signature is valid).
You can later request to the tower information about an appointment by using its the `get_appointment` command and the appointment's `locator`:

```
python -m cli.teos_cli get_appointment a8871e1a03533d6bc5b96ffe9f22a850
```

### Triggering a breach and watching the response

The vigilant Eye of Satoshi is watching the blockchain. In order to check that he is not distracted, let's trigger a breach by sending the `<commitment_tx>` generated by the script above.

```
bitcoin-cli sendrawtransaction <commitment_tx>
```

`bitcoind` will reply with a single line containing the 32 bytes (64 hexadecimal digits) of the transaction id that we just sent, which is now in the mempool.

The transaction will never be confirmed until a block is mined, therefore let's run the following command
```
bitcoin-cli generatetoaddress 1 <my_address>
```

The new block should be received by TEOS, that should detect the breach and send its response transaction. We can see it from the logs:

```
16/07/2020 10:06:05 [ChainMonitor] New block received via zmq  (block_hash=7403b1d108ab3cf59b4786daa2d2bb80abbc782d26240325dde0dba7046d85cf)
16/07/2020 10:06:05 [Watcher] New block received  (block_hash=7403b1d108ab3cf59b4786daa2d2bb80abbc782d26240325dde0dba7046d85cf, prev_block_hash=223bc920b1342ee6053dbc576236af0e24479cbbbc4804124076f82bf51e8d07)
16/07/2020 10:06:05 [Responder] New block received  (block_hash=7403b1d108ab3cf59b4786daa2d2bb80abbc782d26240325dde0dba7046d85cf, prev_block_hash=223bc920b1342ee6053dbc576236af0e24479cbbbc4804124076f82bf51e8d07)
16/07/2020 10:06:05 [Watcher] List of breaches  (breaches={'a8871e1a03533d6bc5b96ffe9f22a850': 'a8871e1a03533d6bc5b96ffe9f22a850b134685ce51c5e97fdd20ee79215a07c'})
16/07/2020 10:06:05 [Watcher] Breach found for locator  (locator=a8871e1a03533d6bc5b96ffe9f22a850, penalty_txid=02d59fb4d903e806d50c5dfa926ee6e97c58305e6f162268edec87b641f9b985, uuid=96ed3ef150aa8e7a1ccc338e91829fc2e65b07af)
16/07/2020 10:06:05 [Watcher] Notifying responder and deleting appointment  (locator=a8871e1a03533d6bc5b96ffe9f22a850, penalty_txid=02d59fb4d903e806d50c5dfa926ee6e97c58305e6f162268edec87b641f9b985, uuid=96ed3ef150aa8e7a1ccc338e91829fc2e65b07af)
16/07/2020 10:06:05 [Carrier] Pushing transaction to the network  (rawtx=020000000001017ca01592e70ed2fd975e1ce55c6834b150a8229ffe6fb9c56b3d53031a1e87a80000000000ffffffff0130ea052a01000000160014458301518e74b664587258bc306d414874f66dc002473044022001240cd80c3aef5a42059ded70b7e41534f1dc34a546ef63d81108b2c734e21802203d42adbdb9a3e14d32a24964fe21f7fd43644f696c0d3c46381b76dc661441f20121035dbe1504fc8bcad68eda6e44071b6167fc136abbc2a2464cbe9be68404af371f00000000, txid=02d59fb4d903e806d50c5dfa926ee6e97c58305e6f162268edec87b641f9b985)
16/07/2020 10:06:05 [AppointmentsDBM] Adding tracker to Responder's db  (uuid=96ed3ef150aa8e7a1ccc338e91829fc2e65b07af)
16/07/2020 10:06:05 [Responder] New tracker added  (dispute_txid=a8871e1a03533d6bc5b96ffe9f22a850b134685ce51c5e97fdd20ee79215a07c, penalty_txid=02d59fb4d903e806d50c5dfa926ee6e97c58305e6f162268edec87b641f9b985, user_id=027572e79dc664c0d954f6bfc6bd4bb35ae9a47ecd0825945bd8363f14b94cc295)
16/07/2020 10:06:05 [AppointmentsDBM] Flagging appointment as triggered  (uuid=96ed3ef150aa8e7a1ccc338e91829fc2e65b07af)
```

Great, the Eye of Satoshi wasn't distracted. In yhis example, the penalty transaction id is 02d59fb4d903e806d50c5dfa926ee6e97c58305e6f162268edec87b641f9b985. Let's see the state of the transaction:

```
bitcoin-cli gettransaction 02d59fb4d903e806d50c5dfa926ee6e97c58305e6f162268edec87b641f9b985
```

The output will indeed confirm that the transaction is known, but not yet confirmed:

```
{
  "amount": 0.00000000,
  "fee": -0.00001000,
  "confirmations": 0,
  "trusted": true,
  "txid": "02d59fb4d903e806d50c5dfa926ee6e97c58305e6f162268edec87b641f9b985",
  "walletconflicts": [
  ],
  "time": 1594893965,
  "timereceived": 1594893965,
  "bip125-replaceable": "no",
  "details": [
    {
      "address": "bcrt1qgkpsz5vwwjmxgkrjtz7rqm2pfp60vmwqzqlxve",
      "category": "send",
      "amount": -49.99998000,
      "label": "",
      "vout": 0,
      "fee": -0.00001000,
      "abandoned": false
    },
    {
      "address": "bcrt1qgkpsz5vwwjmxgkrjtz7rqm2pfp60vmwqzqlxve",
      "category": "receive",
      "amount": 49.99998000,
      "label": "",
      "vout": 0
    }
  ],
  "hex": "020000000001017ca01592e70ed2fd975e1ce55c6834b150a8229ffe6fb9c56b3d53031a1e87a80000000000ffffffff0130ea052a01000000160014458301518e74b664587258bc306d414874f66dc002473044022001240cd80c3aef5a42059ded70b7e41534f1dc34a546ef63d81108b2c734e21802203d42adbdb9a3e14d32a24964fe21f7fd43644f696c0d3c46381b76dc661441f20121035dbe1504fc8bcad68eda6e44071b6167fc136abbc2a2464cbe9be68404af371f00000000"
}
```

Let's mine another block and check again:

```
bitcoin-cli generatetoaddress 1 <my_address>
```

Now running the `gettransaction` command again should show something like this:

```
{
  "amount": 0.00000000,
  "fee": -0.00001000,
  "confirmations": 1,
  "blockhash": "51cbc23f14a8b3cd74eb564e5b29304cbf2e819c90fc6175d34e29f2cbe2b1bc",
  "blockheight": 204,
  "blockindex": 1,
  "blocktime": 1594894314,
  "txid": "02d59fb4d903e806d50c5dfa926ee6e97c58305e6f162268edec87b641f9b985",
  "walletconflicts": [
  ],
  "time": 1594893965,
  "timereceived": 1594893965,
  "bip125-replaceable": "no",
  "details": [
    {
      "address": "bcrt1qgkpsz5vwwjmxgkrjtz7rqm2pfp60vmwqzqlxve",
      "category": "send",
      "amount": -49.99998000,
      "label": "",
      "vout": 0,
      "fee": -0.00001000,
      "abandoned": false
    },
    {
      "address": "bcrt1qgkpsz5vwwjmxgkrjtz7rqm2pfp60vmwqzqlxve",
      "category": "receive",
      "amount": 49.99998000,
      "label": "",
      "vout": 0
    }
  ],
  "hex": "020000000001017ca01592e70ed2fd975e1ce55c6834b150a8229ffe6fb9c56b3d53031a1e87a80000000000ffffffff0130ea052a01000000160014458301518e74b664587258bc306d414874f66dc002473044022001240cd80c3aef5a42059ded70b7e41534f1dc34a546ef63d81108b2c734e21802203d42adbdb9a3e14d32a24964fe21f7fd43644f696c0d3c46381b76dc661441f20121035dbe1504fc8bcad68eda6e44071b6167fc136abbc2a2464cbe9be68404af371f00000000"
}
```

And in fact, `teos.log` also confirms that TEOS is still following the progress:

```
16/07/2020 10:11:54 [Watcher] New block received  (block_hash=51cbc23f14a8b3cd74eb564e5b29304cbf2e819c90fc6175d34e29f2cbe2b1bc, prev_block_hash=7403b1d108ab3cf59b4786daa2d2bb80abbc782d26240325dde0dba7046d85cf)
16/07/2020 10:11:54 [Responder] New block received  (block_hash=51cbc23f14a8b3cd74eb564e5b29304cbf2e819c90fc6175d34e29f2cbe2b1bc, prev_block_hash=7403b1d108ab3cf59b4786daa2d2bb80abbc782d26240325dde0dba7046d85cf)
16/07/2020 10:11:54 [Responder] Confirmation received for transaction  (tx=02d59fb4d903e806d50c5dfa926ee6e97c58305e6f162268edec87b641f9b985)
```
