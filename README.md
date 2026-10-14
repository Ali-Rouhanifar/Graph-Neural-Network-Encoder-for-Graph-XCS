Graph Neural Network Encoder for Graph-XCS — NumPy-Only Implementation

A self-contained, dependency-light GNN encoder that replaces the spectral embedding with a trainable message-passing network implemented entirely in NumPy. All forward and backward passes are hand-derived, so the encoder remains fully differentiable and can be optimized end-to-end without PyTorch or PyTorch Geometric.
