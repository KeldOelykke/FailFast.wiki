[DoubleSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/doubles/DoubleSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectSameFailNoMessage() {
		Double referenceA = null;
		Double referenceB = null;
		try
		{
			if(checker.isDoubleSame(this, referenceA, referenceB))
			{
				failer.failDoubleSame(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectSameFailMessage() {
		Double referenceA = new Double(1d);
		Double referenceB = referenceA;
		try
		{
			if(checker.isDoubleSame(this, referenceA, referenceB))
			{
				failer.failDoubleSame(this, "referenceA", "referenceB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testObjectSameNoFail() {
		Double referenceA = new Double(1d);
		Double referenceB = new Double(1d); // A & B not same reference, but they are equals 
		if(checker.isDoubleSame(this, referenceA, referenceB))
		{
			failer.failDoubleSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DoubleSameTest.testObjectSameFailNoMessage: Double 'referenceA'(null) is same as Double 'referenceB'(null).*

*DoubleSameTest.testObjectSameFailMessage: Double 'referenceA'(1.0) is same as Double 'referenceB'(1.0). Extra info goes here.*
