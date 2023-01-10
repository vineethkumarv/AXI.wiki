## Difference between transfer and transaction    
Transaction contains transfers. Transaction is the whole burst in which number of transfers with individual data with their own address with respect to burst type are being carried out.  

## Invalid cases    

## Can write and read happen in the same location at the same clock cycle  
## How fixed burst occurs using FIFO  
## why WID is removed in AXI4    
AXI4 removes support for write data interleaving. In AXI4, all of the write data for a transaction must be provided
in consecutive transfers on the write data channel.  
With write data interleaving, a slave interface can accept interleaved write data with different AWID values. The
write data interleaving depth is the number of addresses for which a slave can accept interleaved data.
When accessing a slave that supports write data interleaving, write data from different transactions that use the same
AWID cannot be interleaved.
## 4KB boundary..why?  
In AXI 4KB boundary is the restriction of a transfer whose memory access exceeds the partitioned 4096 Bytes boundary. means the memory will be divided into few parts of 4KB like 0 to 4095 and 4096 to 8190