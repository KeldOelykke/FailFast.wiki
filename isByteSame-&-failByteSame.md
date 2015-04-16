[ByteSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/bytes/ByteSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectSameFailNoMessage() {
		Byte referenceA = null;
		Byte referenceB = null;
		try
		{
			if(checker.isByteSame(this, referenceA, referenceB))
			{
				failer.failByteSame(this, "referenceA", "referenceB");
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
		Byte referenceA = new Byte((byte)1);
		Byte referenceB = referenceA;
		try
		{
			if(checker.isByteSame(this, referenceA, referenceB))
			{
				failer.failByteSame(this, "referenceA", "referenceB", "Extra info goes here");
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
		Byte referenceA = new Byte((byte)1);
		Byte referenceB = new Byte((byte)1); // A & B not same reference, but they are equals 
		if(checker.isByteSame(this, referenceA, referenceB))
		{
			failer.failByteSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ByteSameTest.testObjectSameFailNoMessage: Byte 'referenceA'(null) is same as Byte 'referenceB'(null).*

*ByteSameTest.testObjectSameFailMessage: Byte 'referenceA'(1) is same as Byte 'referenceB'(1). Extra info goes here.*