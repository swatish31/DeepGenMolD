# DeepGenMolD
parent SMILES (a known PIK3CA active)
        │  encoder(x, edge_index, edge_attr, batch)
        ▼
   mu  ∈ R^64                       latent mean of the parent
        │  base = mu            (restart r = 0)
        │  base = mu + 0.4·noise (restart r > 0, for diversity)
        ▼
   base ∈ R^64
        │  u = ∇_z prop(z)[PIK3CA] / ‖∇‖      unit potency gradient
        ▼
   z = base − α·u        α ∈ {1.0, 1.5, 2.0, 2.5, 3.0}
        │  decoder.sample(z, temperature = 0.7)
        ▼
   SMILES string → RDKit validity → standardise → score
