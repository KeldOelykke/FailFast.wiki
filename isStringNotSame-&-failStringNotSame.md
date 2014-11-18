[StringNotSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringNotSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringNotSameFailNoMessage() {
		String referenceA = null;
		String referenceB = "b";
		try
		{
			if(checker.isStringNotSame(this, referenceA, referenceB))
			{
				failer.failStringNotSame(this, "referenceA", "referenceB");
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
	public void testStringNotSameFailMessage() {
		String referenceA = "a";
		String referenceB = "b";
		try
		{
			if(checker.isStringNotSame(this, referenceA, referenceB))
			{
				failer.failStringNotSame(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testStringNotSameNoFail() {
		String referenceA = "a";
		String referenceB = "a"; // these get same reference because of hashcode of "a"
		if(checker.isStringNotSame(this, referenceA, referenceB))
		{
			failer.failStringNotSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringNotSameTest.testStringNotSameFailNoMessage: String 'referenceA'(null) is NOT same as String 'referenceB'(b).*

*StringNotSameTest.testStringNotSameFailMessage: String 'referenceA'(a) is NOT same as String 'referenceB'(b). Extra info goes here.*
