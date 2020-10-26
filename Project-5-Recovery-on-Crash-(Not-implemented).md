**'Update' operation is updated!**

here Update operation's prototype is followed
`int update(int table_id, int64_t key, char* value);`

in "main(int argc, const char* argv)" function, you can use input 'u' to see usages implemented
* you can check that command '0' (ascii 0) is for transaction_begin
* , command '1' for update which i already said
* , command '2' for transaction_commit
* , command '3' for transaction_abort

but it was hard for me to implement transaction actions, so I just implemented interface for these functions and update function.

2017/12/21 11:52 pm I implemented some transaction actions in real, but they caused "interleave error" it was caused by memcpy action (but actually it was due to non-initializing. ) So, this code does not operate normally. Also "update operation" works only transaction_begin is preceded ( in my main function ) but also in other main implementation, it would need transaction to be initialized by begin_transaction.
In result, it will not work. Sorry.
