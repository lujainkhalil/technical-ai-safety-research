# Day 1 Diagnostic

**Rules:** 75 minutes. Closed book: no notes, no search, no AI. Pen and paper is fine for maths.
"I don't know" is a valid answer and more useful than a confident guess.
After each answer, give your confidence: 0 = guessing, 1 = unsure, 2 = fairly sure, 3 = certain.

Write your answers in `private/day01_answers.md` (gitignored) and paste them back for review.

---

## A. Linear algebra

1. A is 3×4 and B is 4×2. What shape is AB? Is BA defined? How many scalar multiplications does computing AB take?
2. What does a determinant of 0 tell you geometrically? What does it imply about the inverse and about the columns?
3. u = [1, 2, 2], v = [2, 0, 1]. Compute u·v, ‖u‖ and the cosine similarity of u and v.
4. Explain what an eigenvector is in your own words. What are the eigenvalues of [[2, 0], [0, 3]]?
5. A linear probe scores a hidden state x ∈ ℝᵈ as w·x + b. Geometrically, what is the probe measuring?

## B. Calculus

6. σ(x) = 1 / (1 + e⁻ˣ). Find σ′(x) and write it in terms of σ(x).
7. f(x, y) = x²y + 3y. What is ∇f at (1, 2)?
8. L(w) = (wx − y)². Find dL/dw. Then take one gradient descent step from w = 1 with x = 2, y = 3 and learning rate 0.1. What is the new w?
9. Use a 1D quadratic to explain why a learning rate that's too large makes gradient descent diverge.

## C. Probability and statistics

10. Compute softmax([2, 1, 0]) (two decimal places is fine). What happens if you add 100 to every logit? What if you multiply every logit by 10?
11. The model gives the correct class probability 0.25. What's the cross-entropy loss (natural log)? Why train on negative log-likelihood when what we care about is accuracy?
12. A prompt-injection eval: 12/80 attacks succeed on model A and 18/80 on model B. Is B clearly more vulnerable? What would you compute to find out, and what's your gut answer?
13. Your dissertation reported precision 1.0 and F1 0.9177. What recall does that imply? In practice, what kind of mistake was the model making?

## D. Machine learning and transformers

14. Training loss keeps going down, but validation loss starts rising after epoch 5. What's happening? Name three things you'd try.
15. Explain QLoRA. What does the "Q" do, what does "LoRA" do, what's frozen and what's trained?
16. In scaled dot-product attention, why divide by √dₖ?
17. What do `model.eval()` and `torch.no_grad()` each do, and why do both matter during evaluation?
18. In LLaVA-style models, how does an image end up as something the language model can attend to? Name the components.

## E. Code

19. Without running it, write `matmul(A, B)` in NumPy using only loops (no `@`, `np.dot` or `np.matmul`). Raise an error on mismatched shapes. Then run it and check it against `A @ B` on random matrices.
20. This training loop has at least two bugs. Find them and explain what each does to training.

```python
model = nn.Linear(10, 1)
opt = torch.optim.SGD(model.parameters(), lr=0.01)

for x, y in loader:          # x: (batch, 10), y: (batch,)
    pred = model(x)
    loss = ((pred - y) ** 2).mean()
    loss.backward()
    opt.step()
```

## F. Safety framing

21. In two or three sentences: what's the difference between a jailbreak and a prompt injection? Who is the attacker in each case, and who is the victim?
22. Give one example of an AI system doing what it was rewarded for and not what its designers wanted. Real or hypothetical, but say which.
